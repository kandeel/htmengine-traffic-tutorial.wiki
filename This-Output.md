`ahmed@ahmed-VirtualBox:~$ sudo apt-get install git
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following additional packages will be installed:
  git-man liberror-perl
Suggested packages:
  git-daemon-run | git-daemon-sysvinit git-doc git-el git-email git-gui gitk
  gitweb git-arch git-cvs git-mediawiki git-svn
The following NEW packages will be installed
  git git-man liberror-perl
0 to upgrade, 3 to newly install, 0 to remove and 3 not to upgrade.
Need to get 3,760 kB of archives.
After this operation, 25.6 MB of additional disk space will be used.
Do you want to continue? [Y/n] y^C
ahmed@ahmed-VirtualBox:~$ sudo apt-get install git /y
Reading package lists... Done
E: Unsupported file /y given on commandline
ahmed@ahmed-VirtualBox:~$ sudo apt-get install git -y
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following additional packages will be installed:
  git-man liberror-perl
Suggested packages:
  git-daemon-run | git-daemon-sysvinit git-doc git-el git-email git-gui gitk
  gitweb git-arch git-cvs git-mediawiki git-svn
The following NEW packages will be installed
  git git-man liberror-perl
0 to upgrade, 3 to newly install, 0 to remove and 3 not to upgrade.
Need to get 3,760 kB of archives.
After this operation, 25.6 MB of additional disk space will be used.
Get:1 http://gb.archive.ubuntu.com/ubuntu xenial/main amd64 liberror-perl all 0.17-1.2 [19.6 kB]
Get:2 http://gb.archive.ubuntu.com/ubuntu xenial/main amd64 git-man all 1:2.7.4-0ubuntu1 [735 kB]
Get:3 http://gb.archive.ubuntu.com/ubuntu xenial/main amd64 git amd64 1:2.7.4-0ubuntu1 [3,006 kB]
Fetched 3,760 kB in 3s (1,108 kB/s)
Selecting previously unselected package liberror-perl.
(Reading database ... 173345 files and directories currently installed.)
Preparing to unpack .../liberror-perl_0.17-1.2_all.deb ...
Unpacking liberror-perl (0.17-1.2) ...
Selecting previously unselected package git-man.
Preparing to unpack .../git-man_1%3a2.7.4-0ubuntu1_all.deb ...
Unpacking git-man (1:2.7.4-0ubuntu1) ...
Selecting previously unselected package git.
Preparing to unpack .../git_1%3a2.7.4-0ubuntu1_amd64.deb ...
Unpacking git (1:2.7.4-0ubuntu1) ...
Processing triggers for man-db (2.7.5-1) ...
Setting up liberror-perl (0.17-1.2) ...
Setting up git-man (1:2.7.4-0ubuntu1) ...
Setting up git (1:2.7.4-0ubuntu1) ...
ahmed@ahmed-VirtualBox:~$ sudo apt-get install mysql-server -y
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following additional packages will be installed:
  libaio1 libhtml-template-perl mysql-client-5.7 mysql-client-core-5.7
  mysql-common mysql-server-5.7 mysql-server-core-5.7
Suggested packages:
  libipc-sharedcache-perl mailx tinyca
The following NEW packages will be installed
  libaio1 libhtml-template-perl mysql-client-5.7 mysql-client-core-5.7
  mysql-common mysql-server mysql-server-5.7 mysql-server-core-5.7
0 to upgrade, 8 to newly install, 0 to remove and 3 not to upgrade.
Need to get 18.0 MB of archives.
After this operation, 160 MB of additional disk space will be used.
Get:1 http://gb.archive.ubuntu.com/ubuntu xenial-updates/main amd64 mysql-common all 5.7.12-0ubuntu1 [17.0 kB]
Get:2 http://gb.archive.ubuntu.com/ubuntu xenial/main amd64 libaio1 amd64 0.3.110-2 [6,356 B]
Get:3 http://gb.archive.ubuntu.com/ubuntu xenial-updates/main amd64 mysql-client-core-5.7 amd64 5.7.12-0ubuntu1 [6,122 kB]
Get:4 http://gb.archive.ubuntu.com/ubuntu xenial-updates/main amd64 mysql-client-5.7 amd64 5.7.12-0ubuntu1 [1,693 kB]
Get:5 http://gb.archive.ubuntu.com/ubuntu xenial-updates/main amd64 mysql-server-core-5.7 amd64 5.7.12-0ubuntu1 [7,503 kB]
Get:6 http://gb.archive.ubuntu.com/ubuntu xenial-updates/main amd64 mysql-server-5.7 amd64 5.7.12-0ubuntu1 [2,584 kB]
Get:7 http://gb.archive.ubuntu.com/ubuntu xenial/main amd64 libhtml-template-perl all 2.95-2 [60.4 kB]
Get:8 http://gb.archive.ubuntu.com/ubuntu xenial-updates/main amd64 mysql-server all 5.7.12-0ubuntu1 [10.1 kB]
Fetched 18.0 MB in 2s (6,305 kB/s)   
Preconfiguring packages ...
Selecting previously unselected package mysql-common.
(Reading database ... 174159 files and directories currently installed.)
Preparing to unpack .../mysql-common_5.7.12-0ubuntu1_all.deb ...
Unpacking mysql-common (5.7.12-0ubuntu1) ...
Selecting previously unselected package libaio1:amd64.
Preparing to unpack .../libaio1_0.3.110-2_amd64.deb ...
Unpacking libaio1:amd64 (0.3.110-2) ...
Selecting previously unselected package mysql-client-core-5.7.
Preparing to unpack .../mysql-client-core-5.7_5.7.12-0ubuntu1_amd64.deb ...
Unpacking mysql-client-core-5.7 (5.7.12-0ubuntu1) ...
Selecting previously unselected package mysql-client-5.7.
Preparing to unpack .../mysql-client-5.7_5.7.12-0ubuntu1_amd64.deb ...
Unpacking mysql-client-5.7 (5.7.12-0ubuntu1) ...
Selecting previously unselected package mysql-server-core-5.7.
Preparing to unpack .../mysql-server-core-5.7_5.7.12-0ubuntu1_amd64.deb ...
Unpacking mysql-server-core-5.7 (5.7.12-0ubuntu1) ...
Processing triggers for libc-bin (2.23-0ubuntu3) ...
Processing triggers for man-db (2.7.5-1) ...
Setting up mysql-common (5.7.12-0ubuntu1) ...
update-alternatives: using /etc/mysql/my.cnf.fallback to provide /etc/mysql/my.cnf (my.cnf) in auto mode
Selecting previously unselected package mysql-server-5.7.
(Reading database ... 174323 files and directories currently installed.)
Preparing to unpack .../mysql-server-5.7_5.7.12-0ubuntu1_amd64.deb ...
Unpacking mysql-server-5.7 (5.7.12-0ubuntu1) ...
Selecting previously unselected package libhtml-template-perl.
Preparing to unpack .../libhtml-template-perl_2.95-2_all.deb ...
Unpacking libhtml-template-perl (2.95-2) ...
Selecting previously unselected package mysql-server.
Preparing to unpack .../mysql-server_5.7.12-0ubuntu1_all.deb ...
Unpacking mysql-server (5.7.12-0ubuntu1) ...
Processing triggers for systemd (229-4ubuntu6) ...
Processing triggers for ureadahead (0.100.0-19) ...
Processing triggers for man-db (2.7.5-1) ...
Setting up libaio1:amd64 (0.3.110-2) ...
Setting up mysql-client-core-5.7 (5.7.12-0ubuntu1) ...
Setting up mysql-client-5.7 (5.7.12-0ubuntu1) ...
Setting up mysql-server-core-5.7 (5.7.12-0ubuntu1) ...
Setting up mysql-server-5.7 (5.7.12-0ubuntu1) ...
update-alternatives: using /etc/mysql/mysql.cnf to provide /etc/mysql/my.cnf (my.cnf) in auto mode
Setting up libhtml-template-perl (2.95-2) ...
Setting up mysql-server (5.7.12-0ubuntu1) ...
Processing triggers for libc-bin (2.23-0ubuntu3) ...
Processing triggers for systemd (229-4ubuntu6) ...
Processing triggers for ureadahead (0.100.0-19) ...
ahmed@ahmed-VirtualBox:~$ sudo apt-get install libmysqlclient-dev -y
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following additional packages will be installed:
  libmysqlclient20 zlib1g-dev
The following NEW packages will be installed
  libmysqlclient-dev libmysqlclient20 zlib1g-dev
0 to upgrade, 3 to newly install, 0 to remove and 3 not to upgrade.
Need to get 2,135 kB of archives.
After this operation, 11.9 MB of additional disk space will be used.
Get:1 http://gb.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libmysqlclient20 amd64 5.7.12-0ubuntu1 [810 kB]
Get:2 http://gb.archive.ubuntu.com/ubuntu xenial/main amd64 zlib1g-dev amd64 1:1.2.8.dfsg-2ubuntu4 [168 kB]
Get:3 http://gb.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libmysqlclient-dev amd64 5.7.12-0ubuntu1 [1,158 kB]
Fetched 2,135 kB in 2s (1,062 kB/s)           
Selecting previously unselected package libmysqlclient20:amd64.
(Reading database ... 174425 files and directories currently installed.)
Preparing to unpack .../libmysqlclient20_5.7.12-0ubuntu1_amd64.deb ...
Unpacking libmysqlclient20:amd64 (5.7.12-0ubuntu1) ...
Selecting previously unselected package zlib1g-dev:amd64.
Preparing to unpack .../zlib1g-dev_1%3a1.2.8.dfsg-2ubuntu4_amd64.deb ...
Unpacking zlib1g-dev:amd64 (1:1.2.8.dfsg-2ubuntu4) ...
Selecting previously unselected package libmysqlclient-dev.
Preparing to unpack .../libmysqlclient-dev_5.7.12-0ubuntu1_amd64.deb ...
Unpacking libmysqlclient-dev (5.7.12-0ubuntu1) ...
Processing triggers for libc-bin (2.23-0ubuntu3) ...
Processing triggers for man-db (2.7.5-1) ...
Setting up libmysqlclient20:amd64 (5.7.12-0ubuntu1) ...
Setting up zlib1g-dev:amd64 (1:1.2.8.dfsg-2ubuntu4) ...
Setting up libmysqlclient-dev (5.7.12-0ubuntu1) ...
Processing triggers for libc-bin (2.23-0ubuntu3) ...
ahmed@ahmed-VirtualBox:~$ sudo apt-get install rabbitmq-server -y
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following additional packages will be installed:
  erlang-asn1 erlang-base erlang-corba erlang-crypto erlang-diameter
  erlang-edoc erlang-eldap erlang-erl-docgen erlang-eunit erlang-ic
  erlang-inets erlang-mnesia erlang-nox erlang-odbc erlang-os-mon
  erlang-parsetools erlang-percept erlang-public-key erlang-runtime-tools
  erlang-snmp erlang-ssh erlang-ssl erlang-syntax-tools erlang-tools
  erlang-webtool erlang-xmerl libodbc1 libsctp1
Suggested packages:
  erlang erlang-manpages erlang-doc xsltproc fop erlang-ic-java
  erlang-observer libmyodbc odbc-postgresql tdsodbc unixodbc-bin lksctp-tools
The following NEW packages will be installed
  erlang-asn1 erlang-base erlang-corba erlang-crypto erlang-diameter
  erlang-edoc erlang-eldap erlang-erl-docgen erlang-eunit erlang-ic
  erlang-inets erlang-mnesia erlang-nox erlang-odbc erlang-os-mon
  erlang-parsetools erlang-percept erlang-public-key erlang-runtime-tools
  erlang-snmp erlang-ssh erlang-ssl erlang-syntax-tools erlang-tools
  erlang-webtool erlang-xmerl libodbc1 libsctp1 rabbitmq-server
0 to upgrade, 29 to newly install, 0 to remove and 3 not to upgrade.
Need to get 23.5 MB of archives.
After this operation, 41.2 MB of additional disk space will be used.
Get:1 http://gb.archive.ubuntu.com/ubuntu xenial/main amd64 erlang-base amd64 1:18.3-dfsg-1ubuntu3 [6,962 kB]
Get:2 http://gb.archive.ubuntu.com/ubuntu xenial/main amd64 erlang-asn1 amd64 1:18.3-dfsg-1ubuntu3 [709 kB]
Get:3 http://gb.archive.ubuntu.com/ubuntu xenial/main amd64 erlang-mnesia amd64 1:18.3-dfsg-1ubuntu3 [664 kB]
Get:4 http://gb.archive.ubuntu.com/ubuntu xenial/main amd64 erlang-runtime-tools amd64 1:18.3-dfsg-1ubuntu3 [164 kB]
Get:5 http://gb.archive.ubuntu.com/ubuntu xenial/main amd64 erlang-crypto amd64 1:18.3-dfsg-1ubuntu3 [106 kB]
Get:6 http://gb.archive.ubuntu.com/ubuntu xenial/main amd64 erlang-public-key amd64 1:18.3-dfsg-1ubuntu3 [524 kB]
Get:7 http://gb.archive.ubuntu.com/ubuntu xenial/main amd64 erlang-ssl amd64 1:18.3-dfsg-1ubuntu3 [658 kB]
Get:8 http://gb.archive.ubuntu.com/ubuntu xenial/main amd64 erlang-inets amd64 1:18.3-dfsg-1ubuntu3 [714 kB]
Get:9 http://gb.archive.ubuntu.com/ubuntu xenial/main amd64 erlang-corba amd64 1:18.3-dfsg-1ubuntu3 [2,233 kB]
Get:10 http://gb.archive.ubuntu.com/ubuntu xenial/main amd64 erlang-syntax-tools amd64 1:18.3-dfsg-1ubuntu3 [322 kB]
Get:11 http://gb.archive.ubuntu.com/ubuntu xenial/main amd64 erlang-diameter amd64 1:18.3-dfsg-1ubuntu3 [643 kB]
Get:12 http://gb.archive.ubuntu.com/ubuntu xenial/main amd64 erlang-xmerl amd64 1:18.3-dfsg-1ubuntu3 [956 kB]
Get:13 http://gb.archive.ubuntu.com/ubuntu xenial/main amd64 erlang-edoc amd64 1:18.3-dfsg-1ubuntu3 [293 kB]
Get:14 http://gb.archive.ubuntu.com/ubuntu xenial/main amd64 erlang-eldap amd64 1:18.3-dfsg-1ubuntu3 [99.1 kB]
Get:15 http://gb.archive.ubuntu.com/ubuntu xenial/main amd64 erlang-erl-docgen amd64 1:18.3-dfsg-1ubuntu3 [132 kB]
Get:16 http://gb.archive.ubuntu.com/ubuntu xenial/main amd64 erlang-eunit amd64 1:18.3-dfsg-1ubuntu3 [135 kB]
Get:17 http://gb.archive.ubuntu.com/ubuntu xenial/main amd64 erlang-ic amd64 1:18.3-dfsg-1ubuntu3 [816 kB]
Get:18 http://gb.archive.ubuntu.com/ubuntu xenial/main amd64 libodbc1 amd64 2.3.1-4.1 [180 kB]
Get:19 http://gb.archive.ubuntu.com/ubuntu xenial/main amd64 erlang-odbc amd64 1:18.3-dfsg-1ubuntu3 [47.2 kB]
Get:20 http://gb.archive.ubuntu.com/ubuntu xenial/main amd64 erlang-snmp amd64 1:18.3-dfsg-1ubuntu3 [1,528 kB]
Get:21 http://gb.archive.ubuntu.com/ubuntu xenial/main amd64 erlang-os-mon amd64 1:18.3-dfsg-1ubuntu3 [89.6 kB]
Get:22 http://gb.archive.ubuntu.com/ubuntu xenial/main amd64 erlang-parsetools amd64 1:18.3-dfsg-1ubuntu3 [153 kB]
Get:23 http://gb.archive.ubuntu.com/ubuntu xenial/main amd64 erlang-percept amd64 1:18.3-dfsg-1ubuntu3 [132 kB]
Get:24 http://gb.archive.ubuntu.com/ubuntu xenial/main amd64 erlang-ssh amd64 1:18.3-dfsg-1ubuntu3 [430 kB]
Get:25 http://gb.archive.ubuntu.com/ubuntu xenial/main amd64 erlang-webtool amd64 1:18.3-dfsg-1ubuntu3 [35.6 kB]
Get:26 http://gb.archive.ubuntu.com/ubuntu xenial/main amd64 erlang-tools amd64 1:18.3-dfsg-1ubuntu3 [517 kB]
Get:27 http://gb.archive.ubuntu.com/ubuntu xenial/main amd64 erlang-nox all 1:18.3-dfsg-1ubuntu3 [14.0 kB]
Get:28 http://gb.archive.ubuntu.com/ubuntu xenial/main amd64 libsctp1 amd64 1.0.16+dfsg-3 [8,088 B]
Get:29 http://gb.archive.ubuntu.com/ubuntu xenial/main amd64 rabbitmq-server all 3.5.7-1 [4,251 kB]
Fetched 23.5 MB in 9s (2,359 kB/s)                                             
Selecting previously unselected package erlang-base.
(Reading database ... 174586 files and directories currently installed.)
Preparing to unpack .../erlang-base_1%3a18.3-dfsg-1ubuntu3_amd64.deb ...
Unpacking erlang-base (1:18.3-dfsg-1ubuntu3) ...
Selecting previously unselected package erlang-asn1.
Preparing to unpack .../erlang-asn1_1%3a18.3-dfsg-1ubuntu3_amd64.deb ...
Unpacking erlang-asn1 (1:18.3-dfsg-1ubuntu3) ...
Selecting previously unselected package erlang-mnesia.
Preparing to unpack .../erlang-mnesia_1%3a18.3-dfsg-1ubuntu3_amd64.deb ...
Unpacking erlang-mnesia (1:18.3-dfsg-1ubuntu3) ...
Selecting previously unselected package erlang-runtime-tools.
Preparing to unpack .../erlang-runtime-tools_1%3a18.3-dfsg-1ubuntu3_amd64.deb ...
Unpacking erlang-runtime-tools (1:18.3-dfsg-1ubuntu3) ...
Selecting previously unselected package erlang-crypto.
Preparing to unpack .../erlang-crypto_1%3a18.3-dfsg-1ubuntu3_amd64.deb ...
Unpacking erlang-crypto (1:18.3-dfsg-1ubuntu3) ...
Selecting previously unselected package erlang-public-key.
Preparing to unpack .../erlang-public-key_1%3a18.3-dfsg-1ubuntu3_amd64.deb ...
Unpacking erlang-public-key (1:18.3-dfsg-1ubuntu3) ...
Selecting previously unselected package erlang-ssl.
Preparing to unpack .../erlang-ssl_1%3a18.3-dfsg-1ubuntu3_amd64.deb ...
Unpacking erlang-ssl (1:18.3-dfsg-1ubuntu3) ...
Selecting previously unselected package erlang-inets.
Preparing to unpack .../erlang-inets_1%3a18.3-dfsg-1ubuntu3_amd64.deb ...
Unpacking erlang-inets (1:18.3-dfsg-1ubuntu3) ...
Selecting previously unselected package erlang-corba.
Preparing to unpack .../erlang-corba_1%3a18.3-dfsg-1ubuntu3_amd64.deb ...
Unpacking erlang-corba (1:18.3-dfsg-1ubuntu3) ...
Selecting previously unselected package erlang-syntax-tools.
Preparing to unpack .../erlang-syntax-tools_1%3a18.3-dfsg-1ubuntu3_amd64.deb ...
Unpacking erlang-syntax-tools (1:18.3-dfsg-1ubuntu3) ...
Selecting previously unselected package erlang-diameter.
Preparing to unpack .../erlang-diameter_1%3a18.3-dfsg-1ubuntu3_amd64.deb ...
Unpacking erlang-diameter (1:18.3-dfsg-1ubuntu3) ...
Selecting previously unselected package erlang-xmerl.
Preparing to unpack .../erlang-xmerl_1%3a18.3-dfsg-1ubuntu3_amd64.deb ...
Unpacking erlang-xmerl (1:18.3-dfsg-1ubuntu3) ...
Selecting previously unselected package erlang-edoc.
Preparing to unpack .../erlang-edoc_1%3a18.3-dfsg-1ubuntu3_amd64.deb ...
Unpacking erlang-edoc (1:18.3-dfsg-1ubuntu3) ...
Selecting previously unselected package erlang-eldap.
Preparing to unpack .../erlang-eldap_1%3a18.3-dfsg-1ubuntu3_amd64.deb ...
Unpacking erlang-eldap (1:18.3-dfsg-1ubuntu3) ...
Selecting previously unselected package erlang-erl-docgen.
Preparing to unpack .../erlang-erl-docgen_1%3a18.3-dfsg-1ubuntu3_amd64.deb ...
Unpacking erlang-erl-docgen (1:18.3-dfsg-1ubuntu3) ...
Selecting previously unselected package erlang-eunit.
Preparing to unpack .../erlang-eunit_1%3a18.3-dfsg-1ubuntu3_amd64.deb ...
Unpacking erlang-eunit (1:18.3-dfsg-1ubuntu3) ...
Selecting previously unselected package erlang-ic.
Preparing to unpack .../erlang-ic_1%3a18.3-dfsg-1ubuntu3_amd64.deb ...
Unpacking erlang-ic (1:18.3-dfsg-1ubuntu3) ...
Selecting previously unselected package libodbc1:amd64.
Preparing to unpack .../libodbc1_2.3.1-4.1_amd64.deb ...
Unpacking libodbc1:amd64 (2.3.1-4.1) ...
Selecting previously unselected package erlang-odbc.
Preparing to unpack .../erlang-odbc_1%3a18.3-dfsg-1ubuntu3_amd64.deb ...
Unpacking erlang-odbc (1:18.3-dfsg-1ubuntu3) ...
Selecting previously unselected package erlang-snmp.
Preparing to unpack .../erlang-snmp_1%3a18.3-dfsg-1ubuntu3_amd64.deb ...
Unpacking erlang-snmp (1:18.3-dfsg-1ubuntu3) ...
Selecting previously unselected package erlang-os-mon.
Preparing to unpack .../erlang-os-mon_1%3a18.3-dfsg-1ubuntu3_amd64.deb ...
Unpacking erlang-os-mon (1:18.3-dfsg-1ubuntu3) ...
Selecting previously unselected package erlang-parsetools.
Preparing to unpack .../erlang-parsetools_1%3a18.3-dfsg-1ubuntu3_amd64.deb ...
Unpacking erlang-parsetools (1:18.3-dfsg-1ubuntu3) ...
Selecting previously unselected package erlang-percept.
Preparing to unpack .../erlang-percept_1%3a18.3-dfsg-1ubuntu3_amd64.deb ...
Unpacking erlang-percept (1:18.3-dfsg-1ubuntu3) ...
Selecting previously unselected package erlang-ssh.
Preparing to unpack .../erlang-ssh_1%3a18.3-dfsg-1ubuntu3_amd64.deb ...
Unpacking erlang-ssh (1:18.3-dfsg-1ubuntu3) ...
Selecting previously unselected package erlang-webtool.
Preparing to unpack .../erlang-webtool_1%3a18.3-dfsg-1ubuntu3_amd64.deb ...
Unpacking erlang-webtool (1:18.3-dfsg-1ubuntu3) ...
Selecting previously unselected package erlang-tools.
Preparing to unpack .../erlang-tools_1%3a18.3-dfsg-1ubuntu3_amd64.deb ...
Unpacking erlang-tools (1:18.3-dfsg-1ubuntu3) ...
Selecting previously unselected package erlang-nox.
Preparing to unpack .../erlang-nox_1%3a18.3-dfsg-1ubuntu3_all.deb ...
Unpacking erlang-nox (1:18.3-dfsg-1ubuntu3) ...
Selecting previously unselected package libsctp1:amd64.
Preparing to unpack .../libsctp1_1.0.16+dfsg-3_amd64.deb ...
Unpacking libsctp1:amd64 (1.0.16+dfsg-3) ...
Selecting previously unselected package rabbitmq-server.
Preparing to unpack .../rabbitmq-server_3.5.7-1_all.deb ...
Unpacking rabbitmq-server (3.5.7-1) ...
Processing triggers for man-db (2.7.5-1) ...
Processing triggers for libc-bin (2.23-0ubuntu3) ...
Processing triggers for systemd (229-4ubuntu6) ...
Processing triggers for ureadahead (0.100.0-19) ...
Setting up erlang-base (1:18.3-dfsg-1ubuntu3) ...
Searching for services which depend on erlang and should be started...none found.
Setting up erlang-asn1 (1:18.3-dfsg-1ubuntu3) ...
Setting up erlang-mnesia (1:18.3-dfsg-1ubuntu3) ...
Setting up erlang-runtime-tools (1:18.3-dfsg-1ubuntu3) ...
Setting up erlang-crypto (1:18.3-dfsg-1ubuntu3) ...
Setting up erlang-public-key (1:18.3-dfsg-1ubuntu3) ...
Setting up erlang-ssl (1:18.3-dfsg-1ubuntu3) ...
Setting up erlang-inets (1:18.3-dfsg-1ubuntu3) ...
Setting up erlang-corba (1:18.3-dfsg-1ubuntu3) ...
Setting up erlang-syntax-tools (1:18.3-dfsg-1ubuntu3) ...
Setting up erlang-diameter (1:18.3-dfsg-1ubuntu3) ...
Setting up erlang-xmerl (1:18.3-dfsg-1ubuntu3) ...
Setting up erlang-edoc (1:18.3-dfsg-1ubuntu3) ...
Setting up erlang-eldap (1:18.3-dfsg-1ubuntu3) ...
Setting up erlang-erl-docgen (1:18.3-dfsg-1ubuntu3) ...
Setting up erlang-eunit (1:18.3-dfsg-1ubuntu3) ...
Setting up erlang-ic (1:18.3-dfsg-1ubuntu3) ...
Setting up libodbc1:amd64 (2.3.1-4.1) ...
Setting up erlang-odbc (1:18.3-dfsg-1ubuntu3) ...
Setting up erlang-snmp (1:18.3-dfsg-1ubuntu3) ...
Setting up erlang-os-mon (1:18.3-dfsg-1ubuntu3) ...
Setting up erlang-parsetools (1:18.3-dfsg-1ubuntu3) ...
Setting up erlang-percept (1:18.3-dfsg-1ubuntu3) ...
Setting up erlang-ssh (1:18.3-dfsg-1ubuntu3) ...
Setting up erlang-webtool (1:18.3-dfsg-1ubuntu3) ...
Setting up erlang-tools (1:18.3-dfsg-1ubuntu3) ...
Setting up erlang-nox (1:18.3-dfsg-1ubuntu3) ...
Setting up libsctp1:amd64 (1.0.16+dfsg-3) ...
Setting up rabbitmq-server (3.5.7-1) ...
Adding group `rabbitmq' (GID 131) ...
Done.
Adding system user `rabbitmq' (UID 123) ...
Adding new user `rabbitmq' (UID 123) with group `rabbitmq' ...
Not creating home directory `/var/lib/rabbitmq'.
Processing triggers for libc-bin (2.23-0ubuntu3) ...
Processing triggers for systemd (229-4ubuntu6) ...
Processing triggers for ureadahead (0.100.0-19) ...
ahmed@ahmed-VirtualBox:~$ sudo apt-get install python-dev
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following additional packages will be installed:
  libexpat1-dev libpython-dev libpython2.7-dev python2.7-dev
The following NEW packages will be installed
  libexpat1-dev libpython-dev libpython2.7-dev python-dev python2.7-dev
0 to upgrade, 5 to newly install, 0 to remove and 3 not to upgrade.
Need to get 28.2 MB of archives.
After this operation, 42.1 MB of additional disk space will be used.
Do you want to continue? [Y/n] y
Get:1 http://gb.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libexpat1-dev amd64 2.1.0-7ubuntu0.16.04.1 [115 kB]
Get:2 http://gb.archive.ubuntu.com/ubuntu xenial/main amd64 libpython2.7-dev amd64 2.7.11-7ubuntu1 [27.8 MB]
Get:3 http://gb.archive.ubuntu.com/ubuntu xenial/main amd64 libpython-dev amd64 2.7.11-1 [7,728 B]
Get:4 http://gb.archive.ubuntu.com/ubuntu xenial/main amd64 python2.7-dev amd64 2.7.11-7ubuntu1 [280 kB]
Get:5 http://gb.archive.ubuntu.com/ubuntu xenial/main amd64 python-dev amd64 2.7.11-1 [1,160 B]
Fetched 28.2 MB in 20s (1,383 kB/s)                                            
Selecting previously unselected package libexpat1-dev:amd64.
(Reading database ... 176640 files and directories currently installed.)
Preparing to unpack .../libexpat1-dev_2.1.0-7ubuntu0.16.04.1_amd64.deb ...
Unpacking libexpat1-dev:amd64 (2.1.0-7ubuntu0.16.04.1) ...
Selecting previously unselected package libpython2.7-dev:amd64.
Preparing to unpack .../libpython2.7-dev_2.7.11-7ubuntu1_amd64.deb ...
Unpacking libpython2.7-dev:amd64 (2.7.11-7ubuntu1) ...
Selecting previously unselected package libpython-dev:amd64.
Preparing to unpack .../libpython-dev_2.7.11-1_amd64.deb ...
Unpacking libpython-dev:amd64 (2.7.11-1) ...
Selecting previously unselected package python2.7-dev.
Preparing to unpack .../python2.7-dev_2.7.11-7ubuntu1_amd64.deb ...
Unpacking python2.7-dev (2.7.11-7ubuntu1) ...
Selecting previously unselected package python-dev.
Preparing to unpack .../python-dev_2.7.11-1_amd64.deb ...
Unpacking python-dev (2.7.11-1) ...
Processing triggers for doc-base (0.10.7) ...
Processing 1 added doc-base file...
Processing triggers for man-db (2.7.5-1) ...
Setting up libexpat1-dev:amd64 (2.1.0-7ubuntu0.16.04.1) ...
Setting up libpython2.7-dev:amd64 (2.7.11-7ubuntu1) ...
Setting up libpython-dev:amd64 (2.7.11-1) ...
Setting up python2.7-dev (2.7.11-7ubuntu1) ...
Setting up python-dev (2.7.11-1) ...
ahmed@ahmed-VirtualBox:~$ curl https://bootstrap.pypa.io/get-pip.py | sudo python
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100 1488k  100 1488k    0     0  2224k      0 --:--:-- --:--:-- --:--:-- 2222k
The directory '/home/ahmed/.cache/pip/http' or its parent directory is not owned by the current user and the cache has been disabled. Please check the permissions and owner of that directory. If executing pip with sudo, you may want sudo's -H flag.
The directory '/home/ahmed/.cache/pip' or its parent directory is not owned by the current user and caching wheels has been disabled. check the permissions and owner of that directory. If executing pip with sudo, you may want sudo's -H flag.
Collecting pip
  Downloading pip-8.1.2-py2.py3-none-any.whl (1.2MB)
    100% |████████████████████████████████| 1.2MB 1.2MB/s 
Collecting setuptools
  Downloading setuptools-23.0.0-py2.py3-none-any.whl (435kB)
    100% |████████████████████████████████| 440kB 2.1MB/s 
Collecting wheel
  Downloading wheel-0.29.0-py2.py3-none-any.whl (66kB)
    100% |████████████████████████████████| 71kB 7.1MB/s 
Installing collected packages: pip, setuptools, wheel
Successfully installed pip-8.1.2 setuptools-23.0.0 wheel-0.29.0
ahmed@ahmed-VirtualBox:~$ sudo apt-get install supervisor -y
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following additional packages will be installed:
  python-meld3 python-pkg-resources
Suggested packages:
  python-setuptools supervisor-doc
The following NEW packages will be installed
  python-meld3 python-pkg-resources supervisor
0 to upgrade, 3 to newly install, 0 to remove and 3 not to upgrade.
Need to get 391 kB of archives.
After this operation, 2,001 kB of additional disk space will be used.
Get:1 http://gb.archive.ubuntu.com/ubuntu xenial/main amd64 python-pkg-resources all 20.7.0-1 [108 kB]
Get:2 http://gb.archive.ubuntu.com/ubuntu xenial/universe amd64 python-meld3 all 1.0.2-2 [30.9 kB]
Get:3 http://gb.archive.ubuntu.com/ubuntu xenial/universe amd64 supervisor all 3.2.0-2 [252 kB]
Fetched 391 kB in 0s (444 kB/s) 
Selecting previously unselected package python-pkg-resources.
(Reading database ... 176803 files and directories currently installed.)
Preparing to unpack .../python-pkg-resources_20.7.0-1_all.deb ...
Unpacking python-pkg-resources (20.7.0-1) ...
Selecting previously unselected package python-meld3.
Preparing to unpack .../python-meld3_1.0.2-2_all.deb ...
Unpacking python-meld3 (1.0.2-2) ...
Selecting previously unselected package supervisor.
Preparing to unpack .../supervisor_3.2.0-2_all.deb ...
Unpacking supervisor (3.2.0-2) ...
Processing triggers for systemd (229-4ubuntu6) ...
Processing triggers for ureadahead (0.100.0-19) ...
Processing triggers for man-db (2.7.5-1) ...
Setting up python-pkg-resources (20.7.0-1) ...
Setting up python-meld3 (1.0.2-2) ...
Setting up supervisor (3.2.0-2) ...
Processing triggers for systemd (229-4ubuntu6) ...
Processing triggers for ureadahead (0.100.0-19) ...
ahmed@ahmed-VirtualBox:~$ git clone https://github.com/numenta/numenta-apps
Cloning into 'numenta-apps'...
remote: Counting objects: 31160, done.
remote: Compressing objects: 100% (59/59), done.
remote: Total 31160 (delta 21), reused 0 (delta 0), pack-reused 31100
Receiving objects: 100% (31160/31160), 56.48 MiB | 398.00 KiB/s, done.
Resolving deltas: 100% (20242/20242), done.
Checking connectivity... done.
ahmed@ahmed-VirtualBox:~$ cd numenta-apps/nta.utils/
ahmed@ahmed-VirtualBox:~/numenta-apps/nta.utils$ python setup.py develop --user
running develop
running egg_info
creating nta.utils.egg-info
writing requirements to nta.utils.egg-info/requires.txt
writing nta.utils.egg-info/PKG-INFO
writing top-level names to nta.utils.egg-info/top_level.txt
writing dependency_links to nta.utils.egg-info/dependency_links.txt
writing entry points to nta.utils.egg-info/entry_points.txt
writing manifest file 'nta.utils.egg-info/SOURCES.txt'
reading manifest file 'nta.utils.egg-info/SOURCES.txt'
reading manifest template 'MANIFEST.in'
warning: no files found matching '*.txt' under directory 'nta'
writing manifest file 'nta.utils.egg-info/SOURCES.txt'
running build_ext
Creating /home/ahmed/.local/lib/python2.7/site-packages/nta.utils.egg-link (link to .)
Adding nta.utils 0.0.0 to easy-install.pth file
Installing nta-get-supervisord-state script to /home/ahmed/.local/bin
Installing nta-import-queues script to /home/ahmed/.local/bin
Installing nta-wait-for-supervisord-processes-stopped script to /home/ahmed/.local/bin
Installing nta-wait-for-supervisord-stopped script to /home/ahmed/.local/bin
Installing nta-wait-for-supervisord-running script to /home/ahmed/.local/bin

Installed /home/ahmed/numenta-apps/nta.utils
Processing dependencies for nta.utils==0.0.0
Searching for pytest-xdist==1.8
Reading https://pypi.python.org/simple/pytest-xdist/
Best match: pytest-xdist 1.8
Downloading https://pypi.python.org/packages/27/b8/241fe2a557e81b006469eb5f1e3c52aba7ed58b9dd4bae69109bdc5217ae/pytest-xdist-1.8.zip#md5=9c0b8efe9d43b460f8cf049fa46ce14d
Processing pytest-xdist-1.8.zip
Writing /tmp/easy_install-QE3tau/pytest-xdist-1.8/setup.cfg
Running pytest-xdist-1.8/setup.py -q bdist_egg --dist-dir /tmp/easy_install-QE3tau/pytest-xdist-1.8/egg-dist-tmp-aYqpMC
no previously-included directories found matching '.hg'
creating /home/ahmed/.local/lib/python2.7/site-packages/pytest_xdist-1.8-py2.7.egg
Extracting pytest_xdist-1.8-py2.7.egg to /home/ahmed/.local/lib/python2.7/site-packages
Adding pytest-xdist 1.8 to easy-install.pth file

Installed /home/ahmed/.local/lib/python2.7/site-packages/pytest_xdist-1.8-py2.7.egg
Searching for pytest-cov==1.6
Reading https://pypi.python.org/simple/pytest-cov/
Best match: pytest-cov 1.6
Downloading https://pypi.python.org/packages/44/c8/808b75d2e57bcfd10a32a186f0286524ec914d66426622ee1f92cb46d2dd/pytest-cov-1.6.tar.gz#md5=6da54d74bde9d200de45068ba2ea637a
Processing pytest-cov-1.6.tar.gz
Writing /tmp/easy_install-7JqWim/pytest-cov-1.6/setup.cfg
Running pytest-cov-1.6/setup.py -q bdist_egg --dist-dir /tmp/easy_install-7JqWim/pytest-cov-1.6/egg-dist-tmp-AwLJDz
creating /home/ahmed/.local/lib/python2.7/site-packages/pytest_cov-1.6-py2.7.egg
Extracting pytest_cov-1.6-py2.7.egg to /home/ahmed/.local/lib/python2.7/site-packages
Adding pytest-cov 1.6 to easy-install.pth file

Installed /home/ahmed/.local/lib/python2.7/site-packages/pytest_cov-1.6-py2.7.egg
Searching for pytest==2.5.1
Reading https://pypi.python.org/simple/pytest/
Best match: pytest 2.5.1
Downloading https://pypi.python.org/packages/2c/e8/28d5668bb1d81cab9aa28b715a2c3a6bfdae5b56789f3d5ebc49b8b9fdbd/pytest-2.5.1.tar.gz#md5=4e155a0134e6757b37cc6698c20f3e9f
Processing pytest-2.5.1.tar.gz
Writing /tmp/easy_install-6OWJYp/pytest-2.5.1/setup.cfg
Running pytest-2.5.1/setup.py -q bdist_egg --dist-dir /tmp/easy_install-6OWJYp/pytest-2.5.1/egg-dist-tmp-3CgEik
creating /home/ahmed/.local/lib/python2.7/site-packages/pytest-2.5.1-py2.7.egg
Extracting pytest-2.5.1-py2.7.egg to /home/ahmed/.local/lib/python2.7/site-packages
Adding pytest 2.5.1 to easy-install.pth file
Installing py.test-2.7 script to /home/ahmed/.local/bin
Installing py.test script to /home/ahmed/.local/bin

Installed /home/ahmed/.local/lib/python2.7/site-packages/pytest-2.5.1-py2.7.egg
Searching for unittest2==0.5.1
Reading https://pypi.python.org/simple/unittest2/
Best match: unittest2 0.5.1
Downloading https://pypi.python.org/packages/86/e8/f31a7c9a3b471f6125abc8addd37c17760e00affb45d6db088394a360086/unittest2-0.5.1.tar.gz#md5=a0af5cac92bbbfa0c3b0e99571390e0f
Processing unittest2-0.5.1.tar.gz
Writing /tmp/easy_install-iahmLD/unittest2-0.5.1/setup.cfg
Running unittest2-0.5.1/setup.py -q bdist_egg --dist-dir /tmp/easy_install-iahmLD/unittest2-0.5.1/egg-dist-tmp-cLIJTG
zip_safe flag not set; analyzing archive contents...
unittest2.loader: module references __file__
unittest2.collector: module references __file__
unittest2.test.test_discovery: module references __file__
creating /home/ahmed/.local/lib/python2.7/site-packages/unittest2-0.5.1-py2.7.egg
Extracting unittest2-0.5.1-py2.7.egg to /home/ahmed/.local/lib/python2.7/site-packages
Adding unittest2 0.5.1 to easy-install.pth file
Installing unit2.py script to /home/ahmed/.local/bin
Installing unit2 script to /home/ahmed/.local/bin
Installing unit2 script to /home/ahmed/.local/bin
Installing unit2-2.7 script to /home/ahmed/.local/bin

Installed /home/ahmed/.local/lib/python2.7/site-packages/unittest2-0.5.1-py2.7.egg
Searching for mock==1.0.1
Reading https://pypi.python.org/simple/mock/
Best match: mock 1.0.1
Downloading https://pypi.python.org/packages/a2/52/7edcd94f0afb721a2d559a5b9aae8af4f8f2c79bc63fdbe8a8a6c9b23bbe/mock-1.0.1.tar.gz#md5=c3971991738caa55ec7c356bbc154ee2
Processing mock-1.0.1.tar.gz
Writing /tmp/easy_install-uYcoVS/mock-1.0.1/setup.cfg
Running mock-1.0.1/setup.py -q bdist_egg --dist-dir /tmp/easy_install-uYcoVS/mock-1.0.1/egg-dist-tmp-qut43X
warning: no files found matching '*.png' under directory 'docs'
warning: no files found matching '*.css' under directory 'docs'
warning: no files found matching '*.html' under directory 'docs'
warning: no files found matching '*.js' under directory 'docs'
zip_safe flag not set; analyzing archive contents...
Moving mock-1.0.1-py2.7.egg to /home/ahmed/.local/lib/python2.7/site-packages
Adding mock 1.0.1 to easy-install.pth file

Installed /home/ahmed/.local/lib/python2.7/site-packages/mock-1.0.1-py2.7.egg
Searching for sqlalchemy==0.9.4
Reading https://pypi.python.org/simple/sqlalchemy/
Best match: SQLAlchemy 0.9.4
Downloading https://pypi.python.org/packages/71/21/6376d2370bb8fce901230993c42dcaa5bfb9a4e423203b0823166f647156/SQLAlchemy-0.9.4.tar.gz#md5=c008ea5e2565ec1418ee8461393a99b1
Processing SQLAlchemy-0.9.4.tar.gz
Writing /tmp/easy_install-IejNz9/SQLAlchemy-0.9.4/setup.cfg
Running SQLAlchemy-0.9.4/setup.py -q bdist_egg --dist-dir /tmp/easy_install-IejNz9/SQLAlchemy-0.9.4/egg-dist-tmp-6rLXdL
warning: no files found matching '*.jpg' under directory 'doc'
warning: no files found matching 'distribute_setup.py'
warning: no files found matching 'sa2to3.py'
warning: no files found matching 'ez_setup.py'
no previously-included directories found matching 'doc/build/output'
zip_safe flag not set; analyzing archive contents...
sqlalchemy.testing.plugin.noseplugin: module references __file__
creating /home/ahmed/.local/lib/python2.7/site-packages/SQLAlchemy-0.9.4-py2.7-linux-x86_64.egg
Extracting SQLAlchemy-0.9.4-py2.7-linux-x86_64.egg to /home/ahmed/.local/lib/python2.7/site-packages
Adding SQLAlchemy 0.9.4 to easy-install.pth file

Installed /home/ahmed/.local/lib/python2.7/site-packages/SQLAlchemy-0.9.4-py2.7-linux-x86_64.egg
Searching for pytz==2015.7
Reading https://pypi.python.org/simple/pytz/
Best match: pytz 2015.7
Downloading https://pypi.python.org/packages/97/fa/aa98e08d08615823a2a3b49dbac7cd6d4a5024ac68001f364a93f9e5c796/pytz-2015.7-py2.7.egg#md5=f89213bbd728cb56e94ea4a4740737f3
Processing pytz-2015.7-py2.7.egg
Moving pytz-2015.7-py2.7.egg to /home/ahmed/.local/lib/python2.7/site-packages
Adding pytz 2015.7 to easy-install.pth file

Installed /home/ahmed/.local/lib/python2.7/site-packages/pytz-2015.7-py2.7.egg
Searching for haigha==0.9.0
Reading https://pypi.python.org/simple/haigha/
Best match: haigha 0.9.0
Downloading https://pypi.python.org/packages/d5/13/dded83f1931884ba1edc358adeed54acfe99e11a637f12024068fa8f942c/haigha-0.9.0.tar.gz#md5=4d31ae7d1d9864b2a0f6e6d9021343d9
Processing haigha-0.9.0.tar.gz
Writing /tmp/easy_install-PwfBLe/haigha-0.9.0/setup.cfg
Running haigha-0.9.0/setup.py -q bdist_egg --dist-dir /tmp/easy_install-PwfBLe/haigha-0.9.0/egg-dist-tmp-kWyTtV
no previously-included directories found matching '*.pyc'
zip_safe flag not set; analyzing archive contents...
Moving haigha-0.9.0-py2.7.egg to /home/ahmed/.local/lib/python2.7/site-packages
Adding haigha 0.9.0 to easy-install.pth file

Installed /home/ahmed/.local/lib/python2.7/site-packages/haigha-0.9.0-py2.7.egg
Searching for mysql-python==1.2.5
Reading https://pypi.python.org/simple/mysql-python/
Best match: MySQL-python 1.2.5
Downloading https://pypi.python.org/packages/a5/e9/51b544da85a36a68debe7a7091f068d802fc515a3a202652828c73453cad/MySQL-python-1.2.5.zip#md5=654f75b302db6ed8dc5a898c625e030c
Processing MySQL-python-1.2.5.zip
Writing /tmp/easy_install-FSczK3/MySQL-python-1.2.5/setup.cfg
Running MySQL-python-1.2.5/setup.py -q bdist_egg --dist-dir /tmp/easy_install-FSczK3/MySQL-python-1.2.5/egg-dist-tmp-z6QVWh
In file included from /usr/include/mysql/mysql.h:64:0,
                 from _mysql.c:46:
/usr/include/mysql/mysql/client_plugin.h:97:3: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
   MYSQL_CLIENT_PLUGIN_HEADER
   ^
In file included from /usr/include/mysql/mysql.h:64:0,
                 from _mysql.c:46:
/usr/include/mysql/mysql/client_plugin.h:107:3: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
   MYSQL_CLIENT_PLUGIN_HEADER
   ^
zip_safe flag not set; analyzing archive contents...
Moving MySQL_python-1.2.5-py2.7-linux-x86_64.egg to /home/ahmed/.local/lib/python2.7/site-packages
Adding MySQL-python 1.2.5 to easy-install.pth file

Installed /home/ahmed/.local/lib/python2.7/site-packages/MySQL_python-1.2.5-py2.7-linux-x86_64.egg
Searching for boto==2.38.0
Reading https://pypi.python.org/simple/boto/
Best match: boto 2.38.0
Downloading https://pypi.python.org/packages/e5/6e/13022066f104f6097a7414763c5658d68081ad0bc2b0630a83cd498a6f22/boto-2.38.0.tar.gz#md5=28112f29e9c7b10e12b6917a325e70ce
Processing boto-2.38.0.tar.gz
Writing /tmp/easy_install-ON90sD/boto-2.38.0/setup.cfg
Running boto-2.38.0/setup.py -q bdist_egg --dist-dir /tmp/easy_install-ON90sD/boto-2.38.0/egg-dist-tmp-PgZeji
warning: no files found matching 'boto/mturk/test/*.doctest'
warning: no files found matching 'boto/mturk/test/.gitignore'
zip_safe flag not set; analyzing archive contents...
boto.__init__: module references __file__
boto.connection: module references __file__
boto.vendored.six: module references __path__
creating /home/ahmed/.local/lib/python2.7/site-packages/boto-2.38.0-py2.7.egg
Extracting boto-2.38.0-py2.7.egg to /home/ahmed/.local/lib/python2.7/site-packages
Adding boto 2.38.0 to easy-install.pth file
Installing asadmin script to /home/ahmed/.local/bin
Installing route53 script to /home/ahmed/.local/bin
Installing s3put script to /home/ahmed/.local/bin
Installing mturk script to /home/ahmed/.local/bin
Installing launch_instance script to /home/ahmed/.local/bin
Installing elbadmin script to /home/ahmed/.local/bin
Installing list_instances script to /home/ahmed/.local/bin
Installing cfadmin script to /home/ahmed/.local/bin
Installing lss3 script to /home/ahmed/.local/bin
Installing cq script to /home/ahmed/.local/bin
Installing kill_instance script to /home/ahmed/.local/bin
Installing cwutil script to /home/ahmed/.local/bin
Installing dynamodb_load script to /home/ahmed/.local/bin
Installing glacier script to /home/ahmed/.local/bin
Installing sdbadmin script to /home/ahmed/.local/bin
Installing pyami_sendmail script to /home/ahmed/.local/bin
Installing dynamodb_dump script to /home/ahmed/.local/bin
Installing instance_events script to /home/ahmed/.local/bin
Installing taskadmin script to /home/ahmed/.local/bin
Installing fetch_file script to /home/ahmed/.local/bin
Installing bundle_image script to /home/ahmed/.local/bin

Installed /home/ahmed/.local/lib/python2.7/site-packages/boto-2.38.0-py2.7.egg
Searching for execnet>=1.0.8
Reading https://pypi.python.org/simple/execnet/
Best match: execnet 1.4.1
Downloading https://pypi.python.org/packages/eb/ee/43729e7dee8772e69b3b01715ab9742790be2eace2d18cf53d219b9c31f8/execnet-1.4.1.tar.gz#md5=0ff84b6c79d0dafb7e2971629c4d127a
Processing execnet-1.4.1.tar.gz
Writing /tmp/easy_install-OmPcoT/execnet-1.4.1/setup.cfg
Running execnet-1.4.1/setup.py -q bdist_egg --dist-dir /tmp/easy_install-OmPcoT/execnet-1.4.1/egg-dist-tmp-LWsDEY

Installed /tmp/easy_install-OmPcoT/execnet-1.4.1/.eggs/setuptools_scm-1.11.0-py2.7.egg
zip_safe flag not set; analyzing archive contents...
execnet.gateway: module references __file__
execnet.gateway: module MAY be using inspect.getsource
execnet.gateway: module MAY be using inspect.getsourcefile
execnet.gateway_bootstrap: module references __file__
execnet.gateway_bootstrap: module MAY be using inspect.getsource
execnet.script.socketserverservice: module references __file__
creating /home/ahmed/.local/lib/python2.7/site-packages/execnet-1.4.1-py2.7.egg
Extracting execnet-1.4.1-py2.7.egg to /home/ahmed/.local/lib/python2.7/site-packages
Adding execnet 1.4.1 to easy-install.pth file

Installed /home/ahmed/.local/lib/python2.7/site-packages/execnet-1.4.1-py2.7.egg
Searching for cov-core>=1.6
Reading https://pypi.python.org/simple/cov-core/
Best match: cov-core 1.15.0
Downloading https://pypi.python.org/packages/4b/87/13e75a47b4ba1be06f29f6d807ca99638bedc6b57fa491cd3de891ca2923/cov-core-1.15.0.tar.gz#md5=f519d4cb4c4e52856afb14af52919fe6
Processing cov-core-1.15.0.tar.gz
Writing /tmp/easy_install-kJPE54/cov-core-1.15.0/setup.cfg
Running cov-core-1.15.0/setup.py -q bdist_egg --dist-dir /tmp/easy_install-kJPE54/cov-core-1.15.0/egg-dist-tmp-Kt_tK3
creating /home/ahmed/.local/lib/python2.7/site-packages/cov_core-1.15.0-py2.7.egg
Extracting cov_core-1.15.0-py2.7.egg to /home/ahmed/.local/lib/python2.7/site-packages
Adding cov-core 1.15.0 to easy-install.pth file

Installed /home/ahmed/.local/lib/python2.7/site-packages/cov_core-1.15.0-py2.7.egg
Searching for py>=1.4.19
Reading https://pypi.python.org/simple/py/
Best match: py 1.4.31
Downloading https://pypi.python.org/packages/f4/9a/8dfda23f36600dd701c6722316ba8a3ab4b990261f83e7d3ffc6dfedf7ef/py-1.4.31.tar.gz#md5=5d2c63c56dc3f2115ec35c066ecd582b
Processing py-1.4.31.tar.gz
Writing /tmp/easy_install-tOxksU/py-1.4.31/setup.cfg
Running py-1.4.31/setup.py -q bdist_egg --dist-dir /tmp/easy_install-tOxksU/py-1.4.31/egg-dist-tmp-cOETgf
creating /home/ahmed/.local/lib/python2.7/site-packages/py-1.4.31-py2.7.egg
Extracting py-1.4.31-py2.7.egg to /home/ahmed/.local/lib/python2.7/site-packages
Adding py 1.4.31 to easy-install.pth file

Installed /home/ahmed/.local/lib/python2.7/site-packages/py-1.4.31-py2.7.egg
Searching for apipkg>=1.4
Reading https://pypi.python.org/simple/apipkg/
Best match: apipkg 1.4
Downloading https://pypi.python.org/packages/32/37/6ce6dbaa8035730efa95e60b09498ec17000d137742391ff46974d9ef859/apipkg-1.4.tar.gz#md5=17e5668601a2322aff41548cb957e7c8
Processing apipkg-1.4.tar.gz
Writing /tmp/easy_install-5nfqxH/apipkg-1.4/setup.cfg
Running apipkg-1.4/setup.py -q bdist_egg --dist-dir /tmp/easy_install-5nfqxH/apipkg-1.4/egg-dist-tmp-qObwh9
zip_safe flag not set; analyzing archive contents...
apipkg: module references __file__
apipkg: module references __path__
creating /home/ahmed/.local/lib/python2.7/site-packages/apipkg-1.4-py2.7.egg
Extracting apipkg-1.4-py2.7.egg to /home/ahmed/.local/lib/python2.7/site-packages
Adding apipkg 1.4 to easy-install.pth file

Installed /home/ahmed/.local/lib/python2.7/site-packages/apipkg-1.4-py2.7.egg
Searching for coverage>=3.6
Reading https://pypi.python.org/simple/coverage/
Best match: coverage 4.1
Downloading https://pypi.python.org/packages/3a/ac/a24ec699a86dd084d86589baf9681f734a840320678af4c5a2659a6fe0f0/coverage-4.1.zip#md5=0869119f2d845caaad7d3c51079476bb
Processing coverage-4.1.zip
Writing /tmp/easy_install-OLSFiY/coverage-4.1/setup.cfg
Running coverage-4.1/setup.py -q bdist_egg --dist-dir /tmp/easy_install-OLSFiY/coverage-4.1/egg-dist-tmp-NroS3h
warning: no previously-included files found matching 'ci/appveyor.token'
no previously-included directories found matching 'doc/_build'
no previously-included directories found matching 'tests/eggsrc/build'
no previously-included directories found matching 'tests/eggsrc/dist'
no previously-included directories found matching 'tests/eggsrc/*.egg-info'
warning: no previously-included files matching '*.py[co]' found anywhere in distribution
creating /home/ahmed/.local/lib/python2.7/site-packages/coverage-4.1-py2.7-linux-x86_64.egg
Extracting coverage-4.1-py2.7-linux-x86_64.egg to /home/ahmed/.local/lib/python2.7/site-packages
Adding coverage 4.1 to easy-install.pth file
Installing coverage2 script to /home/ahmed/.local/bin
Installing coverage-2.7 script to /home/ahmed/.local/bin
Installing coverage script to /home/ahmed/.local/bin

Installed /home/ahmed/.local/lib/python2.7/site-packages/coverage-4.1-py2.7-linux-x86_64.egg
Finished processing dependencies for nta.utils==0.0.0
ahmed@ahmed-VirtualBox:~/numenta-apps/nta.utils$ cd ..
ahmed@ahmed-VirtualBox:~/numenta-apps$ cd htmengine/
ahmed@ahmed-VirtualBox:~/numenta-apps/htmengine$ python setup.py develop --user
Running from numpy source directory.
non-existing path in 'numpy/distutils': 'site.cfg'
non-existing path in 'numpy/f2py': 'docs'
non-existing path in 'numpy/f2py': 'f2py.1'
/bin/sh: 1: svnversion: not found
/tmp/easy_install-aI9tJV/numpy-1.9.2/numpy/distutils/system_info.py:1603: UserWarning: 
    Atlas (http://math-atlas.sourceforge.net/) libraries not found.
    Directories to search for the libraries can be specified in the
    numpy/distutils/site.cfg file (section [atlas]) or by setting
    the ATLAS environment variable.
  warnings.warn(AtlasNotFoundError.__doc__)
/tmp/easy_install-aI9tJV/numpy-1.9.2/numpy/distutils/system_info.py:1612: UserWarning: 
    Blas (http://www.netlib.org/blas/) libraries not found.
    Directories to search for the libraries can be specified in the
    numpy/distutils/site.cfg file (section [blas]) or by setting
    the BLAS environment variable.
  warnings.warn(BlasNotFoundError.__doc__)
/tmp/easy_install-aI9tJV/numpy-1.9.2/numpy/distutils/system_info.py:1615: UserWarning: 
    Blas (http://www.netlib.org/blas/) sources not found.
    Directories to search for the sources can be specified in the
    numpy/distutils/site.cfg file (section [blas_src]) or by setting
    the BLAS_SRC environment variable.
  warnings.warn(BlasSrcNotFoundError.__doc__)
/bin/sh: 1: svnversion: not found
non-existing path in 'numpy/lib': 'benchmarks'
/tmp/easy_install-aI9tJV/numpy-1.9.2/numpy/distutils/system_info.py:1505: UserWarning: 
    Atlas (http://math-atlas.sourceforge.net/) libraries not found.
    Directories to search for the libraries can be specified in the
    numpy/distutils/site.cfg file (section [atlas]) or by setting
    the ATLAS environment variable.
  warnings.warn(AtlasNotFoundError.__doc__)
/tmp/easy_install-aI9tJV/numpy-1.9.2/numpy/distutils/system_info.py:1516: UserWarning: 
    Lapack (http://www.netlib.org/lapack/) libraries not found.
    Directories to search for the libraries can be specified in the
    numpy/distutils/site.cfg file (section [lapack]) or by setting
    the LAPACK environment variable.
  warnings.warn(LapackNotFoundError.__doc__)
/tmp/easy_install-aI9tJV/numpy-1.9.2/numpy/distutils/system_info.py:1519: UserWarning: 
    Lapack (http://www.netlib.org/lapack/) sources not found.
    Directories to search for the sources can be specified in the
    numpy/distutils/site.cfg file (section [lapack_src]) or by setting
    the LAPACK_SRC environment variable.
  warnings.warn(LapackSrcNotFoundError.__doc__)
/usr/lib/python2.7/distutils/dist.py:267: UserWarning: Unknown distribution option: 'define_macros'
  warnings.warn(msg)
Could not locate executable gfortran
Could not locate executable f95
Could not locate executable ifort
Could not locate executable ifc
Could not locate executable lf95
Could not locate executable pgfortran
Could not locate executable f90
Could not locate executable f77
Could not locate executable fort
Could not locate executable efort
Could not locate executable efc
Could not locate executable g77
Could not locate executable g95
Could not locate executable pathf95
don't know how to compile Fortran code on platform 'posix'
_configtest.c:1:5: warning: conflicting types for built-in function ‘exp’
 int exp (void);
     ^
_configtest.o: In function `main':
/tmp/easy_install-aI9tJV/numpy-1.9.2/_configtest.c:6: undefined reference to `exp'
collect2: error: ld returned 1 exit status
_configtest.o: In function `main':
/tmp/easy_install-aI9tJV/numpy-1.9.2/_configtest.c:6: undefined reference to `exp'
collect2: error: ld returned 1 exit status
_configtest.c:1:5: warning: conflicting types for built-in function ‘exp’
 int exp (void);
     ^
_configtest.c:4:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main()
     ^
_configtest.c:4:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main()
     ^
_configtest.c:4:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main()
     ^
_configtest.c:4:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main()
     ^
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) >= 0)];
                ^
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) == 4)];
                ^
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) >= 0)];
                ^
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) == 4)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) == 4)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) == 4)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) == 4)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 0)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 0)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 1)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 1)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 3)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 3)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 7)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 7)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 15)];
                ^
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 11)];
                ^
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 9)];
                ^
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 8)];
                ^
_configtest.c:4:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main()
     ^
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) >= 0)];
                ^
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) == 8)];
                ^
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) >= 0)];
                ^
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) == 8)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) == 8)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) == 8)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) == 8)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 0)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 0)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 1)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 1)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 3)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 3)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 7)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 7)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 15)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 15)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 31)];
                ^
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 23)];
                ^
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 19)];
                ^
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 17)];
                ^
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 16)];
                ^
_configtest.c:4:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main()
     ^
_configtest.c: In function ‘main’:
_configtest.c:7:12: error: ‘SIZEOF_LONGDOUBLE’ undeclared (first use in this function)
     (void) SIZEOF_LONGDOUBLE;
            ^
_configtest.c:7:12: note: each undeclared identifier is reported only once for each function it appears in
_configtest.c:4:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main()
     ^
_configtest.c: In function ‘main’:
_configtest.c:7:12: error: ‘SIZEOF_LONGDOUBLE’ undeclared (first use in this function)
     (void) SIZEOF_LONGDOUBLE;
            ^
_configtest.c:7:12: note: each undeclared identifier is reported only once for each function it appears in
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) >= 0)];
                ^
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) == 8)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) == 8)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) == 12)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) == 12)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) == 16)];
                ^
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) >= 0)];
                ^
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) == 8)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) == 8)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) == 12)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) == 12)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) == 16)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) == 16)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) == 8)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) == 8)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) == 12)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) == 12)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) == 16)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) == 16)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 0)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 0)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 1)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 1)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 3)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 3)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 7)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 7)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 15)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 15)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 31)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 31)];
                ^
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 63)];
                ^
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 47)];
                ^
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 39)];
                ^
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 35)];
                ^
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 33)];
                ^
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) <= 32)];
                ^
_configtest.c:5:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:7:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) >= 0)];
                ^
_configtest.c:5:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:7:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) == 4)];
                ^
_configtest.c:7:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:5:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:7:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) == 4)];
                ^
_configtest.c:7:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:5:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:7:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) == 8)];
                ^
_configtest.c:5:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:7:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) >= 0)];
                ^
_configtest.c:5:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:7:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) == 4)];
                ^
_configtest.c:7:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:5:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:7:16: error: size of array ‘test_array’ is negative
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) == 4)];
                ^
_configtest.c:7:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
_configtest.c:5:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:7:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) == 8)];
                ^
_configtest.c:4:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main()
     ^
_configtest.c:5:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:7:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) >= 0)];
                ^
_configtest.c:5:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:7:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) == 8)];
                ^
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) >= 0)];
                ^
_configtest.c:3:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main ()
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:16: warning: variable ‘test_array’ set but not used [-Wunused-but-set-variable]
     static int test_array [1 - 2 * !(((long) (sizeof (npy_check_sizeof_type))) == 8)];
                ^
_configtest.c:4:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main()
     ^
_configtest.c:1:5: warning: conflicting types for built-in function ‘exp’
 int exp (void);
     ^
_configtest.o: In function `main':
/tmp/easy_install-aI9tJV/numpy-1.9.2/_configtest.c:6: undefined reference to `exp'
collect2: error: ld returned 1 exit status
_configtest.o: In function `main':
/tmp/easy_install-aI9tJV/numpy-1.9.2/_configtest.c:6: undefined reference to `exp'
collect2: error: ld returned 1 exit status
_configtest.c:1:5: warning: conflicting types for built-in function ‘exp’
 int exp (void);
     ^
_configtest.c:1:5: warning: conflicting types for built-in function ‘asin’
 int asin (void);
     ^
_configtest.c:2:5: warning: conflicting types for built-in function ‘cos’
 int cos (void);
     ^
_configtest.c:3:5: warning: conflicting types for built-in function ‘log’
 int log (void);
     ^
_configtest.c:4:5: warning: conflicting types for built-in function ‘fabs’
 int fabs (void);
     ^
_configtest.c:5:5: warning: conflicting types for built-in function ‘tanh’
 int tanh (void);
     ^
_configtest.c:6:5: warning: conflicting types for built-in function ‘atan’
 int atan (void);
     ^
_configtest.c:7:5: warning: conflicting types for built-in function ‘acos’
 int acos (void);
     ^
_configtest.c:8:5: warning: conflicting types for built-in function ‘floor’
 int floor (void);
     ^
_configtest.c:9:5: warning: conflicting types for built-in function ‘fmod’
 int fmod (void);
     ^
_configtest.c:10:5: warning: conflicting types for built-in function ‘sqrt’
 int sqrt (void);
     ^
_configtest.c:11:5: warning: conflicting types for built-in function ‘cosh’
 int cosh (void);
     ^
_configtest.c:12:5: warning: conflicting types for built-in function ‘modf’
 int modf (void);
     ^
_configtest.c:13:5: warning: conflicting types for built-in function ‘sinh’
 int sinh (void);
     ^
_configtest.c:14:5: warning: conflicting types for built-in function ‘frexp’
 int frexp (void);
     ^
_configtest.c:15:5: warning: conflicting types for built-in function ‘exp’
 int exp (void);
     ^
_configtest.c:16:5: warning: conflicting types for built-in function ‘tan’
 int tan (void);
     ^
_configtest.c:17:5: warning: conflicting types for built-in function ‘ceil’
 int ceil (void);
     ^
_configtest.c:18:5: warning: conflicting types for built-in function ‘log10’
 int log10 (void);
     ^
_configtest.c:19:5: warning: conflicting types for built-in function ‘sin’
 int sin (void);
     ^
_configtest.c:20:5: warning: conflicting types for built-in function ‘ldexp’
 int ldexp (void);
     ^
_configtest.c:5:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main()
     ^
_configtest.c:5:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main()
     ^
_configtest.c:5:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main()
     ^
_configtest.c:5:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main()
     ^
_configtest.c:5:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main()
     ^
_configtest.c:5:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main()
     ^
_configtest.c:5:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main()
     ^
_configtest.c:5:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main()
     ^
_configtest.c:5:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main()
     ^
_configtest.c:1:5: warning: conflicting types for built-in function ‘log2’
 int log2 (void);
     ^
_configtest.c:2:5: warning: conflicting types for built-in function ‘pow’
 int pow (void);
     ^
_configtest.c:4:5: warning: conflicting types for built-in function ‘exp2’
 int exp2 (void);
     ^
_configtest.c:5:5: warning: conflicting types for built-in function ‘atan2’
 int atan2 (void);
     ^
_configtest.c:6:5: warning: conflicting types for built-in function ‘rint’
 int rint (void);
     ^
_configtest.c:8:5: warning: conflicting types for built-in function ‘nextafter’
 int nextafter (void);
     ^
_configtest.c:9:5: warning: conflicting types for built-in function ‘trunc’
 int trunc (void);
     ^
_configtest.c: In function ‘main’:
_configtest.c:5:3: warning: statement with no effect [-Wunused-value]
   __builtin_isnan(5.);
   ^
_configtest.c: In function ‘main’:
_configtest.c:5:3: warning: statement with no effect [-Wunused-value]
   __builtin_isinf(5.);
   ^
_configtest.c: In function ‘main’:
_configtest.c:5:3: warning: statement with no effect [-Wunused-value]
   __builtin_isfinite(5.);
   ^
_configtest.c: In function ‘main’:
_configtest.c:5:3: warning: statement with no effect [-Wunused-value]
   __builtin_bswap32(5u);
   ^
_configtest.c: In function ‘main’:
_configtest.c:5:3: warning: statement with no effect [-Wunused-value]
   __builtin_bswap64(5u);
   ^
_configtest.c: In function ‘main’:
_configtest.c:5:3: warning: statement with no effect [-Wunused-value]
   __builtin_expect(5, 0);
   ^
_configtest.c: In function ‘main’:
_configtest.c:6:3: warning: statement with no effect [-Wunused-value]
   attribute_optimize_unroll_loops;
   ^
_configtest.c: In function ‘main’:
_configtest.c:6:3: warning: statement with no effect [-Wunused-value]
   attribute_optimize_opt_3;
   ^
_configtest.c: In function ‘main’:
_configtest.c:6:3: warning: statement with no effect [-Wunused-value]
   attribute_nonnull;
   ^
_configtest.c: In function ‘main’:
_configtest.c:6:3: warning: useless ‘__thread’ in empty declaration
   __thread;
   ^
_configtest.c:6:3: warning: empty declaration
_configtest.c:1:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int __declspec(thread) a;
     ^
_configtest.c: In function ‘__declspec’:
_configtest.c:1:24: error: expected declaration specifiers before ‘a’
 int __declspec(thread) a;
                        ^
_configtest.c:5:17: error: expected ‘=’, ‘,’, ‘;’, ‘asm’ or ‘__attribute__’ before ‘{’ token
 int main (void) {
                 ^
_configtest.c:1:5: warning: type of ‘thread’ defaults to ‘int’ [-Wimplicit-int]
 int __declspec(thread) a;
     ^
_configtest.c:8:1: error: expected ‘{’ at end of input
 }
 ^
_configtest.c:8:1: warning: control reaches end of non-void function [-Wreturn-type]
 }
 ^
_configtest.c:1:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int __declspec(thread) a;
     ^
_configtest.c: In function ‘__declspec’:
_configtest.c:1:24: error: expected declaration specifiers before ‘a’
 int __declspec(thread) a;
                        ^
_configtest.c:5:17: error: expected ‘=’, ‘,’, ‘;’, ‘asm’ or ‘__attribute__’ before ‘{’ token
 int main (void) {
                 ^
_configtest.c:1:5: warning: type of ‘thread’ defaults to ‘int’ [-Wimplicit-int]
 int __declspec(thread) a;
     ^
_configtest.c:8:1: error: expected ‘{’ at end of input
 }
 ^
_configtest.c:8:1: warning: control reaches end of non-void function [-Wreturn-type]
 }
 ^
_configtest.c:1:5: warning: conflicting types for built-in function ‘cosf’
 int cosf (void);
     ^
_configtest.c:2:5: warning: conflicting types for built-in function ‘coshf’
 int coshf (void);
     ^
_configtest.c:3:5: warning: conflicting types for built-in function ‘rintf’
 int rintf (void);
     ^
_configtest.c:4:5: warning: conflicting types for built-in function ‘fabsf’
 int fabsf (void);
     ^
_configtest.c:5:5: warning: conflicting types for built-in function ‘floorf’
 int floorf (void);
     ^
_configtest.c:6:5: warning: conflicting types for built-in function ‘nextafterf’
 int nextafterf (void);
     ^
_configtest.c:7:5: warning: conflicting types for built-in function ‘tanhf’
 int tanhf (void);
     ^
_configtest.c:8:5: warning: conflicting types for built-in function ‘log10f’
 int log10f (void);
     ^
_configtest.c:9:5: warning: conflicting types for built-in function ‘logf’
 int logf (void);
     ^
_configtest.c:10:5: warning: conflicting types for built-in function ‘sinhf’
 int sinhf (void);
     ^
_configtest.c:11:5: warning: conflicting types for built-in function ‘acosf’
 int acosf (void);
     ^
_configtest.c:12:5: warning: conflicting types for built-in function ‘sqrtf’
 int sqrtf (void);
     ^
_configtest.c:13:5: warning: conflicting types for built-in function ‘ldexpf’
 int ldexpf (void);
     ^
_configtest.c:14:5: warning: conflicting types for built-in function ‘hypotf’
 int hypotf (void);
     ^
_configtest.c:15:5: warning: conflicting types for built-in function ‘log2f’
 int log2f (void);
     ^
_configtest.c:16:5: warning: conflicting types for built-in function ‘exp2f’
 int exp2f (void);
     ^
_configtest.c:17:5: warning: conflicting types for built-in function ‘atanf’
 int atanf (void);
     ^
_configtest.c:18:5: warning: conflicting types for built-in function ‘fmodf’
 int fmodf (void);
     ^
_configtest.c:19:5: warning: conflicting types for built-in function ‘atan2f’
 int atan2f (void);
     ^
_configtest.c:20:5: warning: conflicting types for built-in function ‘modff’
 int modff (void);
     ^
_configtest.c:21:5: warning: conflicting types for built-in function ‘ceilf’
 int ceilf (void);
     ^
_configtest.c:22:5: warning: conflicting types for built-in function ‘log1pf’
 int log1pf (void);
     ^
_configtest.c:23:5: warning: conflicting types for built-in function ‘asinf’
 int asinf (void);
     ^
_configtest.c:24:5: warning: conflicting types for built-in function ‘copysignf’
 int copysignf (void);
     ^
_configtest.c:25:5: warning: conflicting types for built-in function ‘acoshf’
 int acoshf (void);
     ^
_configtest.c:26:5: warning: conflicting types for built-in function ‘sinf’
 int sinf (void);
     ^
_configtest.c:27:5: warning: conflicting types for built-in function ‘tanf’
 int tanf (void);
     ^
_configtest.c:28:5: warning: conflicting types for built-in function ‘atanhf’
 int atanhf (void);
     ^
_configtest.c:29:5: warning: conflicting types for built-in function ‘truncf’
 int truncf (void);
     ^
_configtest.c:30:5: warning: conflicting types for built-in function ‘asinhf’
 int asinhf (void);
     ^
_configtest.c:31:5: warning: conflicting types for built-in function ‘frexpf’
 int frexpf (void);
     ^
_configtest.c:32:5: warning: conflicting types for built-in function ‘powf’
 int powf (void);
     ^
_configtest.c:33:5: warning: conflicting types for built-in function ‘expf’
 int expf (void);
     ^
_configtest.c:34:5: warning: conflicting types for built-in function ‘expm1f’
 int expm1f (void);
     ^
_configtest.c:1:5: warning: conflicting types for built-in function ‘tanhl’
 int tanhl (void);
     ^
_configtest.c:2:5: warning: conflicting types for built-in function ‘log10l’
 int log10l (void);
     ^
_configtest.c:3:5: warning: conflicting types for built-in function ‘nextafterl’
 int nextafterl (void);
     ^
_configtest.c:4:5: warning: conflicting types for built-in function ‘coshl’
 int coshl (void);
     ^
_configtest.c:5:5: warning: conflicting types for built-in function ‘cosl’
 int cosl (void);
     ^
_configtest.c:6:5: warning: conflicting types for built-in function ‘floorl’
 int floorl (void);
     ^
_configtest.c:7:5: warning: conflicting types for built-in function ‘rintl’
 int rintl (void);
     ^
_configtest.c:8:5: warning: conflicting types for built-in function ‘fabsl’
 int fabsl (void);
     ^
_configtest.c:9:5: warning: conflicting types for built-in function ‘acosl’
 int acosl (void);
     ^
_configtest.c:10:5: warning: conflicting types for built-in function ‘ldexpl’
 int ldexpl (void);
     ^
_configtest.c:11:5: warning: conflicting types for built-in function ‘sqrtl’
 int sqrtl (void);
     ^
_configtest.c:12:5: warning: conflicting types for built-in function ‘logl’
 int logl (void);
     ^
_configtest.c:13:5: warning: conflicting types for built-in function ‘expm1l’
 int expm1l (void);
     ^
_configtest.c:14:5: warning: conflicting types for built-in function ‘hypotl’
 int hypotl (void);
     ^
_configtest.c:15:5: warning: conflicting types for built-in function ‘log2l’
 int log2l (void);
     ^
_configtest.c:16:5: warning: conflicting types for built-in function ‘copysignl’
 int copysignl (void);
     ^
_configtest.c:17:5: warning: conflicting types for built-in function ‘exp2l’
 int exp2l (void);
     ^
_configtest.c:18:5: warning: conflicting types for built-in function ‘atanl’
 int atanl (void);
     ^
_configtest.c:19:5: warning: conflicting types for built-in function ‘frexpl’
 int frexpl (void);
     ^
_configtest.c:20:5: warning: conflicting types for built-in function ‘atan2l’
 int atan2l (void);
     ^
_configtest.c:21:5: warning: conflicting types for built-in function ‘sinhl’
 int sinhl (void);
     ^
_configtest.c:22:5: warning: conflicting types for built-in function ‘fmodl’
 int fmodl (void);
     ^
_configtest.c:23:5: warning: conflicting types for built-in function ‘log1pl’
 int log1pl (void);
     ^
_configtest.c:24:5: warning: conflicting types for built-in function ‘asinl’
 int asinl (void);
     ^
_configtest.c:25:5: warning: conflicting types for built-in function ‘ceill’
 int ceill (void);
     ^
_configtest.c:26:5: warning: conflicting types for built-in function ‘sinl’
 int sinl (void);
     ^
_configtest.c:27:5: warning: conflicting types for built-in function ‘acoshl’
 int acoshl (void);
     ^
_configtest.c:28:5: warning: conflicting types for built-in function ‘atanhl’
 int atanhl (void);
     ^
_configtest.c:29:5: warning: conflicting types for built-in function ‘tanl’
 int tanl (void);
     ^
_configtest.c:30:5: warning: conflicting types for built-in function ‘truncl’
 int truncl (void);
     ^
_configtest.c:31:5: warning: conflicting types for built-in function ‘powl’
 int powl (void);
     ^
_configtest.c:32:5: warning: conflicting types for built-in function ‘expl’
 int expl (void);
     ^
_configtest.c:33:5: warning: conflicting types for built-in function ‘modfl’
 int modfl (void);
     ^
_configtest.c:34:5: warning: conflicting types for built-in function ‘asinhl’
 int asinhl (void);
     ^
_configtest.c:5:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main()
     ^
_configtest.c:5:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main()
     ^
_configtest.c:5:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main()
     ^
_configtest.c:5:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main()
     ^
_configtest.c:5:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main()
     ^
_configtest.c: In function ‘main’:
_configtest.c:8:12: error: ‘HAVE_DECL_SIGNBIT’ undeclared (first use in this function)
     (void) HAVE_DECL_SIGNBIT;
            ^
_configtest.c:8:12: note: each undeclared identifier is reported only once for each function it appears in
_configtest.c:5:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main()
     ^
_configtest.c: In function ‘main’:
_configtest.c:8:12: error: ‘HAVE_DECL_SIGNBIT’ undeclared (first use in this function)
     (void) HAVE_DECL_SIGNBIT;
            ^
_configtest.c:8:12: note: each undeclared identifier is reported only once for each function it appears in
_configtest.c:5:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main()
     ^
_configtest.c:5:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main()
     ^
_configtest.c:5:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main()
     ^
_configtest.c:4:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main() {
     ^
_configtest.c:4:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main() {
     ^
_configtest.c:4:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main() {
     ^
_configtest.c:1:5: warning: conflicting types for built-in function ‘cexp’
 int cexp (void);
     ^
_configtest.c:2:5: warning: conflicting types for built-in function ‘clog’
 int clog (void);
     ^
_configtest.c:3:5: warning: conflicting types for built-in function ‘ccos’
 int ccos (void);
     ^
_configtest.c:4:5: warning: conflicting types for built-in function ‘cimag’
 int cimag (void);
     ^
_configtest.c:5:5: warning: conflicting types for built-in function ‘cabs’
 int cabs (void);
     ^
_configtest.c:6:5: warning: conflicting types for built-in function ‘cpow’
 int cpow (void);
     ^
_configtest.c:7:5: warning: conflicting types for built-in function ‘csqrt’
 int csqrt (void);
     ^
_configtest.c:8:5: warning: conflicting types for built-in function ‘carg’
 int carg (void);
     ^
_configtest.c:9:5: warning: conflicting types for built-in function ‘creal’
 int creal (void);
     ^
_configtest.c:10:5: warning: conflicting types for built-in function ‘csin’
 int csin (void);
     ^
_configtest.c:1:5: warning: conflicting types for built-in function ‘ccosf’
 int ccosf (void);
     ^
_configtest.c:2:5: warning: conflicting types for built-in function ‘cargf’
 int cargf (void);
     ^
_configtest.c:3:5: warning: conflicting types for built-in function ‘csqrtf’
 int csqrtf (void);
     ^
_configtest.c:4:5: warning: conflicting types for built-in function ‘cpowf’
 int cpowf (void);
     ^
_configtest.c:5:5: warning: conflicting types for built-in function ‘cexpf’
 int cexpf (void);
     ^
_configtest.c:6:5: warning: conflicting types for built-in function ‘crealf’
 int crealf (void);
     ^
_configtest.c:7:5: warning: conflicting types for built-in function ‘csinf’
 int csinf (void);
     ^
_configtest.c:8:5: warning: conflicting types for built-in function ‘cabsf’
 int cabsf (void);
     ^
_configtest.c:9:5: warning: conflicting types for built-in function ‘clogf’
 int clogf (void);
     ^
_configtest.c:10:5: warning: conflicting types for built-in function ‘cimagf’
 int cimagf (void);
     ^
_configtest.c:1:5: warning: conflicting types for built-in function ‘csqrtl’
 int csqrtl (void);
     ^
_configtest.c:2:5: warning: conflicting types for built-in function ‘cargl’
 int cargl (void);
     ^
_configtest.c:3:5: warning: conflicting types for built-in function ‘cexpl’
 int cexpl (void);
     ^
_configtest.c:4:5: warning: conflicting types for built-in function ‘ccosl’
 int ccosl (void);
     ^
_configtest.c:5:5: warning: conflicting types for built-in function ‘cpowl’
 int cpowl (void);
     ^
_configtest.c:6:5: warning: conflicting types for built-in function ‘cimagl’
 int cimagl (void);
     ^
_configtest.c:7:5: warning: conflicting types for built-in function ‘csinl’
 int csinl (void);
     ^
_configtest.c:8:5: warning: conflicting types for built-in function ‘creall’
 int creall (void);
     ^
_configtest.c:9:5: warning: conflicting types for built-in function ‘clogl’
 int clogl (void);
     ^
_configtest.c:10:5: warning: conflicting types for built-in function ‘cabsl’
 int cabsl (void);
     ^
_configtest.c:4:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main()
     ^
File: build/src.linux-x86_64-2.7/numpy/core/include/numpy/config.h
#define HAVE_ENDIAN_H 1
#define SIZEOF_PY_INTPTR_T 8
#define SIZEOF_OFF_T 8
#define SIZEOF_PY_LONG_LONG 8
#define MATHLIB m
#define HAVE_SIN 1
#define HAVE_COS 1
#define HAVE_TAN 1
#define HAVE_SINH 1
#define HAVE_COSH 1
#define HAVE_TANH 1
#define HAVE_FABS 1
#define HAVE_FLOOR 1
#define HAVE_CEIL 1
#define HAVE_SQRT 1
#define HAVE_LOG10 1
#define HAVE_LOG 1
#define HAVE_EXP 1
#define HAVE_ASIN 1
#define HAVE_ACOS 1
#define HAVE_ATAN 1
#define HAVE_FMOD 1
#define HAVE_MODF 1
#define HAVE_FREXP 1
#define HAVE_LDEXP 1
#define HAVE_RINT 1
#define HAVE_TRUNC 1
#define HAVE_EXP2 1
#define HAVE_LOG2 1
#define HAVE_ATAN2 1
#define HAVE_POW 1
#define HAVE_NEXTAFTER 1
#define HAVE_STRTOLL 1
#define HAVE_STRTOULL 1
#define HAVE_XMMINTRIN_H 1
#define HAVE_EMMINTRIN_H 1
#define HAVE___BUILTIN_ISNAN 1
#define HAVE___BUILTIN_ISINF 1
#define HAVE___BUILTIN_ISFINITE 1
#define HAVE___BUILTIN_BSWAP32 1
#define HAVE___BUILTIN_BSWAP64 1
#define HAVE___BUILTIN_EXPECT 1
#define HAVE__MM_LOAD_PS 1
#define HAVE__MM_LOAD_PD 1
#define HAVE_ATTRIBUTE_OPTIMIZE_UNROLL_LOOPS 1
#define HAVE_ATTRIBUTE_OPTIMIZE_OPT_3 1
#define HAVE_ATTRIBUTE_NONNULL 1
#define HAVE___THREAD 1
#define HAVE_SINF 1
#define HAVE_COSF 1
#define HAVE_TANF 1
#define HAVE_SINHF 1
#define HAVE_COSHF 1
#define HAVE_TANHF 1
#define HAVE_FABSF 1
#define HAVE_FLOORF 1
#define HAVE_CEILF 1
#define HAVE_RINTF 1
#define HAVE_TRUNCF 1
#define HAVE_SQRTF 1
#define HAVE_LOG10F 1
#define HAVE_LOGF 1
#define HAVE_LOG1PF 1
#define HAVE_EXPF 1
#define HAVE_EXPM1F 1
#define HAVE_ASINF 1
#define HAVE_ACOSF 1
#define HAVE_ATANF 1
#define HAVE_ASINHF 1
#define HAVE_ACOSHF 1
#define HAVE_ATANHF 1
#define HAVE_HYPOTF 1
#define HAVE_ATAN2F 1
#define HAVE_POWF 1
#define HAVE_FMODF 1
#define HAVE_MODFF 1
#define HAVE_FREXPF 1
#define HAVE_LDEXPF 1
#define HAVE_EXP2F 1
#define HAVE_LOG2F 1
#define HAVE_COPYSIGNF 1
#define HAVE_NEXTAFTERF 1
#define HAVE_SINL 1
#define HAVE_COSL 1
#define HAVE_TANL 1
#define HAVE_SINHL 1
#define HAVE_COSHL 1
#define HAVE_TANHL 1
#define HAVE_FABSL 1
#define HAVE_FLOORL 1
#define HAVE_CEILL 1
#define HAVE_RINTL 1
#define HAVE_TRUNCL 1
#define HAVE_SQRTL 1
#define HAVE_LOG10L 1
#define HAVE_LOGL 1
#define HAVE_LOG1PL 1
#define HAVE_EXPL 1
#define HAVE_EXPM1L 1
#define HAVE_ASINL 1
#define HAVE_ACOSL 1
#define HAVE_ATANL 1
#define HAVE_ASINHL 1
#define HAVE_ACOSHL 1
#define HAVE_ATANHL 1
#define HAVE_HYPOTL 1
#define HAVE_ATAN2L 1
#define HAVE_POWL 1
#define HAVE_FMODL 1
#define HAVE_MODFL 1
#define HAVE_FREXPL 1
#define HAVE_LDEXPL 1
#define HAVE_EXP2L 1
#define HAVE_LOG2L 1
#define HAVE_COPYSIGNL 1
#define HAVE_NEXTAFTERL 1
#define HAVE_DECL_SIGNBIT
#define HAVE_COMPLEX_H 1
#define HAVE_CREAL 1
#define HAVE_CIMAG 1
#define HAVE_CABS 1
#define HAVE_CARG 1
#define HAVE_CEXP 1
#define HAVE_CSQRT 1
#define HAVE_CLOG 1
#define HAVE_CCOS 1
#define HAVE_CSIN 1
#define HAVE_CPOW 1
#define HAVE_CREALF 1
#define HAVE_CIMAGF 1
#define HAVE_CABSF 1
#define HAVE_CARGF 1
#define HAVE_CEXPF 1
#define HAVE_CSQRTF 1
#define HAVE_CLOGF 1
#define HAVE_CCOSF 1
#define HAVE_CSINF 1
#define HAVE_CPOWF 1
#define HAVE_CREALL 1
#define HAVE_CIMAGL 1
#define HAVE_CABSL 1
#define HAVE_CARGL 1
#define HAVE_CEXPL 1
#define HAVE_CSQRTL 1
#define HAVE_CLOGL 1
#define HAVE_CCOSL 1
#define HAVE_CSINL 1
#define HAVE_CPOWL 1
#define ENABLE_SEPARATE_COMPILATION 1
#define HAVE_LDOUBLE_INTEL_EXTENDED_16_BYTES_LE 1
#ifndef __cplusplus
/* #undef inline */
#endif

#ifndef _NPY_NPY_CONFIG_H_
#error config.h should never be included directly, include npy_config.h instead
#endif

EOF
_configtest.c:1:5: warning: conflicting types for built-in function ‘exp’
 int exp (void);
     ^
_configtest.o: In function `main':
/tmp/easy_install-aI9tJV/numpy-1.9.2/_configtest.c:6: undefined reference to `exp'
collect2: error: ld returned 1 exit status
_configtest.o: In function `main':
/tmp/easy_install-aI9tJV/numpy-1.9.2/_configtest.c:6: undefined reference to `exp'
collect2: error: ld returned 1 exit status
_configtest.c:1:5: warning: conflicting types for built-in function ‘exp’
 int exp (void);
     ^
_configtest.c:4:5: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 int main()
     ^
_configtest.c:3:1: warning: function declaration isn’t a prototype [-Wstrict-prototypes]
 main()
 ^
File: build/src.linux-x86_64-2.7/numpy/core/include/numpy/_numpyconfig.h
#define NPY_HAVE_ENDIAN_H 1
#define NPY_SIZEOF_SHORT SIZEOF_SHORT
#define NPY_SIZEOF_INT SIZEOF_INT
#define NPY_SIZEOF_LONG SIZEOF_LONG
#define NPY_SIZEOF_FLOAT 4
#define NPY_SIZEOF_COMPLEX_FLOAT 8
#define NPY_SIZEOF_DOUBLE 8
#define NPY_SIZEOF_COMPLEX_DOUBLE 16
#define NPY_SIZEOF_LONGDOUBLE 16
#define NPY_SIZEOF_COMPLEX_LONGDOUBLE 32
#define NPY_SIZEOF_PY_INTPTR_T 8
#define NPY_SIZEOF_OFF_T 8
#define NPY_SIZEOF_PY_LONG_LONG 8
#define NPY_SIZEOF_LONGLONG 8
#define NPY_NO_SMP 0
#define NPY_HAVE_DECL_ISNAN
#define NPY_HAVE_DECL_ISINF
#define NPY_HAVE_DECL_ISFINITE
#define NPY_HAVE_DECL_SIGNBIT
#define NPY_USE_C99_COMPLEX 1
#define NPY_HAVE_COMPLEX_DOUBLE 1
#define NPY_HAVE_COMPLEX_FLOAT 1
#define NPY_HAVE_COMPLEX_LONG_DOUBLE 1
#define NPY_ENABLE_SEPARATE_COMPILATION 1
#define NPY_USE_C99_FORMATS 1
#define NPY_VISIBILITY_HIDDEN __attribute__((visibility("hidden")))
#define NPY_ABI_VERSION 0x01000009
#define NPY_API_VERSION 0x00000009

#ifndef __STDC_FORMAT_MACROS
#define __STDC_FORMAT_MACROS 1
#endif

EOF
### Warning:  Using unoptimized lapack ###
### Warning:  Using unoptimized lapack ###
warning: no previously-included files matching '*.pyc' found anywhere in distribution
warning: no previously-included files matching '*.pyo' found anywhere in distribution
warning: no previously-included files matching '*.pyd' found anywhere in distribution
numpy/core/src/multiarray/lowlevel_strided_loops.c.src: In function ‘_aligned_strided_to_contig_size1_srcstride0’:
numpy/core/src/multiarray/lowlevel_strided_loops.c.src:203:15: warning: unused variable ‘temp’ [-Wunused-variable]
     @type@ temp;
               ^
In file included from numpy/core/include/numpy/ufuncobject.h:317:0,
                 from numpy/core/src/private/ufunc_override.h:7,
                 from numpy/core/src/multiarray/multiarraymodule.c:57:
build/src.linux-x86_64-2.7/numpy/core/include/numpy/__ufunc_api.h:241:1: warning: ‘_import_umath’ defined but not used [-Wunused-function]
 _import_umath(void)
 ^
numpy/core/src/multiarray/conversion_utils.c: In function ‘PyArray_PyIntAsIntp_ErrMsg’:
numpy/core/src/multiarray/conversion_utils.c:903:2: warning: label ‘overflow_check’ defined but not used [-Wunused-label]
  overflow_check:
  ^
In file included from /usr/include/python2.7/Python.h:81:0,
                 from numpy/core/src/multiarray/scalartypes.c.src:3:
numpy/core/src/multiarray/scalartypes.c.src: In function ‘gentype_alloc’:
/usr/include/python2.7/objimpl.h:164:66: warning: right-hand operand of comma expression has no effect [-Wunused-value]
     ( Py_TYPE(op) = (typeobj), _Py_NewReference((PyObject *)(op)), (op) )
                                                                  ^
numpy/core/src/multiarray/scalartypes.c.src:117:9: note: in expansion of macro ‘PyObject_INIT’
         PyObject_INIT(obj, type);
         ^
numpy/linalg/lapack_lite/dlamch.c: In function ‘dlamc4_’:
numpy/linalg/lapack_lite/dlamch.c:720:13: warning: variable ‘i__1’ set but not used [-Wunused-but-set-variable]
     integer i__1;
             ^
numpy/linalg/lapack_lite/dlamch.c: In function ‘dlamc5_’:
numpy/linalg/lapack_lite/dlamch.c:834:13: warning: variable ‘i__1’ set but not used [-Wunused-but-set-variable]
     integer i__1;
             ^
numpy/linalg/lapack_lite/blas_lite.c: In function ‘cgemm_’:
numpy/linalg/lapack_lite/blas_lite.c:352:20: warning: variable ‘ncola’ set but not used [-Wunused-but-set-variable]
     static integer ncola;
                    ^
numpy/linalg/lapack_lite/blas_lite.c: In function ‘dgemm_’:
numpy/linalg/lapack_lite/blas_lite.c:6624:20: warning: variable ‘ncola’ set but not used [-Wunused-but-set-variable]
     static integer ncola;
                    ^
numpy/linalg/lapack_lite/blas_lite.c: In function ‘sgemm_’:
numpy/linalg/lapack_lite/blas_lite.c:11190:20: warning: variable ‘ncola’ set but not used [-Wunused-but-set-variable]
     static integer ncola;
                    ^
numpy/linalg/lapack_lite/blas_lite.c: In function ‘zgemm_’:
numpy/linalg/lapack_lite/blas_lite.c:15222:20: warning: variable ‘ncola’ set but not used [-Wunused-but-set-variable]
     static integer ncola;
                    ^
numpy/linalg/lapack_lite/blas_lite.c: At top level:
numpy/linalg/lapack_lite/blas_lite.c:24:16: warning: ‘c__1’ defined but not used [-Wunused-variable]
 static integer c__1 = 1;
                ^
numpy/linalg/lapack_lite/dlapack_lite.c: In function ‘claed7_’:
numpy/linalg/lapack_lite/dlapack_lite.c:9857:59: warning: variable ‘ind2’ set but not used [-Wunused-but-set-variable]
     static integer i__, k, n1, n2, iq, iw, iz, ptr, ind1, ind2, indx, curr,
                                                           ^
numpy/linalg/lapack_lite/dlapack_lite.c:9857:53: warning: variable ‘ind1’ set but not used [-Wunused-but-set-variable]
     static integer i__, k, n1, n2, iq, iw, iz, ptr, ind1, ind2, indx, curr,
                                                     ^
numpy/linalg/lapack_lite/dlapack_lite.c: In function ‘dbdsqr_’:
numpy/linalg/lapack_lite/dlapack_lite.c:27451:23: warning: variable ‘sminlo’ set but not used [-Wunused-but-set-variable]
     static doublereal sminlo, tolmul;
                       ^
numpy/linalg/lapack_lite/dlapack_lite.c: In function ‘sbdsqr_’:
numpy/linalg/lapack_lite/dlapack_lite.c:64393:17: warning: variable ‘sminlo’ set but not used [-Wunused-but-set-variable]
     static real sminlo, tolmul;
                 ^
numpy/linalg/lapack_lite/zlapack_lite.c: In function ‘zlaed7_’:
numpy/linalg/lapack_lite/zlapack_lite.c:10000:59: warning: variable ‘ind2’ set but not used [-Wunused-but-set-variable]
     static integer i__, k, n1, n2, iq, iw, iz, ptr, ind1, ind2, indx, curr,
                                                           ^
numpy/linalg/lapack_lite/zlapack_lite.c:10000:53: warning: variable ‘ind1’ set but not used [-Wunused-but-set-variable]
     static integer i__, k, n1, n2, iq, iw, iz, ptr, ind1, ind2, indx, curr,
                                                     ^
numpy/linalg/lapack_lite/dlamch.c: In function ‘dlamc4_’:
numpy/linalg/lapack_lite/dlamch.c:720:13: warning: variable ‘i__1’ set but not used [-Wunused-but-set-variable]
     integer i__1;
             ^
numpy/linalg/lapack_lite/dlamch.c: In function ‘dlamc5_’:
numpy/linalg/lapack_lite/dlamch.c:834:13: warning: variable ‘i__1’ set but not used [-Wunused-but-set-variable]
     integer i__1;
             ^
numpy/linalg/lapack_lite/blas_lite.c: In function ‘cgemm_’:
numpy/linalg/lapack_lite/blas_lite.c:352:20: warning: variable ‘ncola’ set but not used [-Wunused-but-set-variable]
     static integer ncola;
                    ^
numpy/linalg/lapack_lite/blas_lite.c: In function ‘dgemm_’:
numpy/linalg/lapack_lite/blas_lite.c:6624:20: warning: variable ‘ncola’ set but not used [-Wunused-but-set-variable]
     static integer ncola;
                    ^
numpy/linalg/lapack_lite/blas_lite.c: In function ‘sgemm_’:
numpy/linalg/lapack_lite/blas_lite.c:11190:20: warning: variable ‘ncola’ set but not used [-Wunused-but-set-variable]
     static integer ncola;
                    ^
numpy/linalg/lapack_lite/blas_lite.c: In function ‘zgemm_’:
numpy/linalg/lapack_lite/blas_lite.c:15222:20: warning: variable ‘ncola’ set but not used [-Wunused-but-set-variable]
     static integer ncola;
                    ^
numpy/linalg/lapack_lite/blas_lite.c: At top level:
numpy/linalg/lapack_lite/blas_lite.c:24:16: warning: ‘c__1’ defined but not used [-Wunused-variable]
 static integer c__1 = 1;
                ^
numpy/linalg/lapack_lite/dlapack_lite.c: In function ‘claed7_’:
numpy/linalg/lapack_lite/dlapack_lite.c:9857:59: warning: variable ‘ind2’ set but not used [-Wunused-but-set-variable]
     static integer i__, k, n1, n2, iq, iw, iz, ptr, ind1, ind2, indx, curr,
                                                           ^
numpy/linalg/lapack_lite/dlapack_lite.c:9857:53: warning: variable ‘ind1’ set but not used [-Wunused-but-set-variable]
     static integer i__, k, n1, n2, iq, iw, iz, ptr, ind1, ind2, indx, curr,
                                                     ^
numpy/linalg/lapack_lite/dlapack_lite.c: In function ‘dbdsqr_’:
numpy/linalg/lapack_lite/dlapack_lite.c:27451:23: warning: variable ‘sminlo’ set but not used [-Wunused-but-set-variable]
     static doublereal sminlo, tolmul;
                       ^
numpy/linalg/lapack_lite/dlapack_lite.c: In function ‘sbdsqr_’:
numpy/linalg/lapack_lite/dlapack_lite.c:64393:17: warning: variable ‘sminlo’ set but not used [-Wunused-but-set-variable]
     static real sminlo, tolmul;
                 ^
numpy/linalg/lapack_lite/zlapack_lite.c: In function ‘zlaed7_’:
numpy/linalg/lapack_lite/zlapack_lite.c:10000:59: warning: variable ‘ind2’ set but not used [-Wunused-but-set-variable]
     static integer i__, k, n1, n2, iq, iw, iz, ptr, ind1, ind2, indx, curr,
                                                           ^
numpy/linalg/lapack_lite/zlapack_lite.c:10000:53: warning: variable ‘ind1’ set but not used [-Wunused-but-set-variable]
     static integer i__, k, n1, n2, iq, iw, iz, ptr, ind1, ind2, indx, curr,
                                                     ^
zip_safe flag not set; analyzing archive contents...
numpy._import_tools: module references __file__
numpy._import_tools: module references __path__
numpy.lib.utils: module references __file__
numpy.lib.utils: module references __path__
numpy.lib.utils: module MAY be using inspect.getsource
numpy.lib.utils: module MAY be using inspect.getsourcefile
numpy.testing.utils: module references __file__
numpy.testing.noseclasses: module references __file__
numpy.testing.nosetester: module references __file__
numpy.f2py.setup: module references __file__
numpy.f2py.diagnose: module references __file__
numpy.f2py.f2py2e: module references __file__
numpy.doc.__init__: module references __file__
numpy.distutils.misc_util: module references __file__
numpy.distutils.npy_pkg_config: module references __file__
numpy.distutils.exec_command: module references __file__
numpy.distutils.system_info: module references __file__
numpy.distutils.command.build_src: module references __file__
numpy.distutils.fcompiler.__init__: module references __file__
numpy.distutils.fcompiler.compaq: module references __file__
numpy.core.setup: module references __file__
numpy.core.cversions: module references __file__
numpy.core.generate_numpy_api: module references __file__
numpy.core.setup_common: module references __file__

Installed /home/ahmed/numenta-apps/htmengine/.eggs/numpy-1.9.2-py2.7-linux-x86_64.egg
running develop
running egg_info
creating htmengine.egg-info
writing requirements to htmengine.egg-info/requires.txt
writing htmengine.egg-info/PKG-INFO
writing top-level names to htmengine.egg-info/top_level.txt
writing dependency_links to htmengine.egg-info/dependency_links.txt
writing manifest file 'htmengine.egg-info/SOURCES.txt'
reading manifest file 'htmengine.egg-info/SOURCES.txt'
reading manifest template 'MANIFEST.in'
warning: no files found matching '*.csv' under directory 'htmengine'
writing manifest file 'htmengine.egg-info/SOURCES.txt'
running build_ext
Creating /home/ahmed/.local/lib/python2.7/site-packages/htmengine.egg-link (link to .)
Adding htmengine 0.0.0 to easy-install.pth file

Installed /home/ahmed/numenta-apps/htmengine
Processing dependencies for htmengine==0.0.0
Searching for psutil==1.0.1
Reading https://pypi.python.org/simple/psutil/
Best match: psutil 1.0.1
Downloading https://pypi.python.org/packages/94/50/7c9e94cf6cdbf4e4e41d2e318094c2b0d58d3bb9196017fb6e4897adf277/psutil-1.0.1.tar.gz#md5=823455a93ff85f284cef0716d1c7a8ce
Processing psutil-1.0.1.tar.gz
Writing /tmp/easy_install-CDonGK/psutil-1.0.1/setup.cfg
Running psutil-1.0.1/setup.py -q bdist_egg --dist-dir /tmp/easy_install-CDonGK/psutil-1.0.1/egg-dist-tmp-U98UG_
zip_safe flag not set; analyzing archive contents...
Moving psutil-1.0.1-py2.7-linux-x86_64.egg to /home/ahmed/.local/lib/python2.7/site-packages
Adding psutil 1.0.1 to easy-install.pth file

Installed /home/ahmed/.local/lib/python2.7/site-packages/psutil-1.0.1-py2.7-linux-x86_64.egg
Searching for nupic==0.3.4
Reading https://pypi.python.org/simple/nupic/
Best match: nupic 0.3.4
Downloading https://pypi.python.org/packages/6e/92/ee65ece73871ada70e6785638a344c24d08142197da443d73acd81c03d00/nupic-0.3.4.tar.gz#md5=18ab2794594f938250abf0c16aff0794
Processing nupic-0.3.4.tar.gz
Writing /tmp/easy_install-kPDwhq/nupic-0.3.4/setup.cfg
Running nupic-0.3.4/setup.py -q bdist_egg --dist-dir /tmp/easy_install-kPDwhq/nupic-0.3.4/egg-dist-tmp-_hQGkx
creating /home/ahmed/.local/lib/python2.7/site-packages/nupic-0.3.4-py2.7.egg
Extracting nupic-0.3.4-py2.7.egg to /home/ahmed/.local/lib/python2.7/site-packages
Adding nupic 0.3.4 to easy-install.pth file

Installed /home/ahmed/.local/lib/python2.7/site-packages/nupic-0.3.4-py2.7.egg
Searching for validictory==0.9.1
Reading https://pypi.python.org/simple/validictory/
Best match: validictory 0.9.1
Downloading https://pypi.python.org/packages/aa/57/2b29d7886815854a648ad3503e616f2164a78467fdd603fa8adf0dee028e/validictory-0.9.1.tar.gz#md5=f521ef655bb4f2c60afcaede190d86c2
Processing validictory-0.9.1.tar.gz
Writing /tmp/easy_install-Aqhb0h/validictory-0.9.1/setup.cfg
Running validictory-0.9.1/setup.py -q bdist_egg --dist-dir /tmp/easy_install-Aqhb0h/validictory-0.9.1/egg-dist-tmp-RGEjgi
warning: no files found matching 'CHANGELOG.txt'
zip_safe flag not set; analyzing archive contents...
Moving validictory-0.9.1-py2.7.egg to /home/ahmed/.local/lib/python2.7/site-packages
Adding validictory 0.9.1 to easy-install.pth file

Installed /home/ahmed/.local/lib/python2.7/site-packages/validictory-0.9.1-py2.7.egg
Searching for msgpack-python==0.3.0
Reading https://pypi.python.org/simple/msgpack-python/
Best match: msgpack-python 0.3.0
Downloading https://pypi.python.org/packages/ed/a6/08df2ee416908f13276bd570d1bb0fb65d7eedb8654797a9d6177897a9f5/msgpack-python-0.3.0.tar.gz#md5=10dec96c90992b0f6e38bdf0cc5a8e79
Processing msgpack-python-0.3.0.tar.gz
Writing /tmp/easy_install-D94v7b/msgpack-python-0.3.0/setup.cfg
Running msgpack-python-0.3.0/setup.py -q bdist_egg --dist-dir /tmp/easy_install-D94v7b/msgpack-python-0.3.0/egg-dist-tmp-7ov3ip
cc1plus: warning: command line option ‘-Wstrict-prototypes’ is valid for C/ObjC but not for C++
cc1plus: warning: command line option ‘-Wstrict-prototypes’ is valid for C/ObjC but not for C++
msgpack/_unpacker.pyx: In function ‘PyObject* __pyx_pf_7msgpack_9_unpacker_unpackb(PyObject*, PyObject*, PyObject*, PyObject*, int, PyObject*, PyObject*, PyObject*)’:
msgpack/_unpacker.pyx:113:30: warning: comparison between signed and unsigned integer expressions [-Wsign-compare]
msgpack/_unpacker.pyx: In function ‘PyObject* __pyx_f_7msgpack_9_unpacker_8Unpacker_read_from_file(__pyx_obj_7msgpack_9_unpacker_Unpacker*)’:
msgpack/_unpacker.pyx:293:18: warning: comparison between signed and unsigned integer expressions [-Wsign-compare]
                     self.max_buffer_size - (self.buf_tail - self.buf_head)
                  ^
msgpack/_unpacker.pyx: In function ‘PyObject* __pyx_pf_7msgpack_9_unpacker_8Unpacker_8read_bytes(__pyx_obj_7msgpack_9_unpacker_Unpacker*, Py_ssize_t)’:
msgpack/_unpacker.pyx:328:18: warning: comparison between signed and unsigned integer expressions [-Wsign-compare]
         nread = min(self.buf_tail - self.buf_head, nbytes)
                  ^
In file included from msgpack/unpack.h:235:0,
                 from msgpack/_unpacker.cpp:259:
msgpack/unpack_template.h: In function ‘int template_execute(template_context*, const char*, size_t, size_t*) [with bool construct = false; size_t = long unsigned int]’:
msgpack/unpack_template.h:357:3: warning: ‘obj’ may be used uninitialized in this function [-Wmaybe-uninitialized]
   c->map_key = obj;
   ^
zip_safe flag not set; analyzing archive contents...
Moving msgpack_python-0.3.0-py2.7-linux-x86_64.egg to /home/ahmed/.local/lib/python2.7/site-packages
Adding msgpack-python 0.3.0 to easy-install.pth file

Installed /home/ahmed/.local/lib/python2.7/site-packages/msgpack_python-0.3.0-py2.7-linux-x86_64.egg
Searching for requests==2.0.1
Reading https://pypi.python.org/simple/requests/
Best match: requests 2.0.1
Downloading https://pypi.python.org/packages/1c/8e/376c93bb72bdae6a754797b8e31370df1e996e8b7dcc928e66691dbf611a/requests-2.0.1.tar.gz#md5=38e61c2856d2ba2782286730241975e6
Processing requests-2.0.1.tar.gz
Writing /tmp/easy_install-CYssnX/requests-2.0.1/setup.cfg
Running requests-2.0.1/setup.py -q bdist_egg --dist-dir /tmp/easy_install-CYssnX/requests-2.0.1/egg-dist-tmp-qesQT7
creating /home/ahmed/.local/lib/python2.7/site-packages/requests-2.0.1-py2.7.egg
Extracting requests-2.0.1-py2.7.egg to /home/ahmed/.local/lib/python2.7/site-packages
Adding requests 2.0.1 to easy-install.pth file

Installed /home/ahmed/.local/lib/python2.7/site-packages/requests-2.0.1-py2.7.egg
Searching for nupic.bindings==0.2.1
Reading https://pypi.python.org/simple/nupic.bindings/
Best match: nupic.bindings 0.2.1
Downloading https://pypi.python.org/packages/1a/38/cbc6a50ca46ff5b0503b5555af06dcf951675ba72d46968e2aacb9115963/nupic.bindings-0.2.1-py2.7-linux-x86_64.egg#md5=064dd5ea07c477c411100c46b618f05c
Processing nupic.bindings-0.2.1-py2.7-linux-x86_64.egg
creating /home/ahmed/.local/lib/python2.7/site-packages/nupic.bindings-0.2.1-py2.7-linux-x86_64.egg
Extracting nupic.bindings-0.2.1-py2.7-linux-x86_64.egg to /home/ahmed/.local/lib/python2.7/site-packages
Adding nupic.bindings 0.2.1 to easy-install.pth file

Installed /home/ahmed/.local/lib/python2.7/site-packages/nupic.bindings-0.2.1-py2.7-linux-x86_64.egg
Searching for pycapnp==0.5.5
Reading https://pypi.python.org/simple/pycapnp/
Best match: pycapnp 0.5.5
Downloading https://pypi.python.org/packages/a2/f4/c115dbf48fe1d360cc80c0ef2ae2020a4c6d5db26a65f6807e5b557ead8f/pycapnp-0.5.5.tar.gz#md5=71570126bbec8b38f992b1e8feebaeab
Processing pycapnp-0.5.5.tar.gz
Writing /tmp/easy_install-S9vU03/pycapnp-0.5.5/setup.cfg
Running pycapnp-0.5.5/setup.py -q bdist_egg --dist-dir /tmp/easy_install-S9vU03/pycapnp-0.5.5/egg-dist-tmp-bVzwRZ
/tmp/easy_install-S9vU03/pycapnp-0.5.5/temp/timer_create9Zfu5o.c:1:1: warning: return type defaults to ‘int’ [-Wimplicit-int]
 main (int argc, char **argv) {
 ^
/tmp/easy_install-S9vU03/pycapnp-0.5.5/temp/timer_create9Zfu5o.c: In function ‘main’:
/tmp/easy_install-S9vU03/pycapnp-0.5.5/temp/timer_create9Zfu5o.c:2:5: warning: implicit declaration of function ‘timer_create’ [-Wimplicit-function-declaration]
     timer_create();
     ^
/tmp/easy_install-S9vU03/pycapnp-0.5.5/temp/tmpgWsy4T/tmp/easy_install-S9vU03/pycapnp-0.5.5/temp/timer_create9Zfu5o.o: In function `main':
timer_create9Zfu5o.c:(.text+0x15): undefined reference to `timer_create'
collect2: error: ld returned 1 exit status
/tmp/easy_install-S9vU03/pycapnp-0.5.5/temp/tmpgWsy4T/vers.cpp:4:26: fatal error: capnp/common.h: No such file or directory
compilation terminated.
*WARNING* no libcapnp detected. Will download and build it from source now. If you have C++ Cap'n Proto installed, it may be out of date or is not being detected. Downloading and building libcapnp may take a while.
fetching https://capnproto.org/capnproto-c++-0.5.1.2.tar.gz into /tmp/easy_install-S9vU03/pycapnp-0.5.5/bundled
src/capnp/schema.c++: In member function 'bool capnp::InterfaceSchema::extends(capnp::InterfaceSchema, capnp::uint&) const':
src/capnp/schema.c++:602:12: error: converting to 'bool' from 'std::nullptr_t' requires direct-initialization [-fpermissive]
     return nullptr;
            ^
make: *** [src/capnp/schema.lo] Error 1
make: *** Waiting for unfinished jobs....
Traceback (most recent call last):
  File "setup.py", line 27, in <module>
    dependency_links = depLinks,
  File "/usr/lib/python2.7/distutils/core.py", line 151, in setup
    dist.run_commands()
  File "/usr/lib/python2.7/distutils/dist.py", line 953, in run_commands
    self.run_command(cmd)
  File "/usr/lib/python2.7/distutils/dist.py", line 972, in run_command
    cmd_obj.run()
  File "/usr/local/lib/python2.7/dist-packages/setuptools/command/develop.py", line 34, in run
    self.install_for_development()
  File "/usr/local/lib/python2.7/dist-packages/setuptools/command/develop.py", line 133, in install_for_development
    self.process_distribution(None, self.dist, not self.no_deps)
  File "/usr/local/lib/python2.7/dist-packages/setuptools/command/easy_install.py", line 741, in process_distribution
    [requirement], self.local_index, self.easy_install
  File "/usr/local/lib/python2.7/dist-packages/pkg_resources/__init__.py", line 826, in resolve
    dist = best[req.key] = env.best_match(req, ws, installer)
  File "/usr/local/lib/python2.7/dist-packages/pkg_resources/__init__.py", line 1092, in best_match
    return self.obtain(req, installer)
  File "/usr/local/lib/python2.7/dist-packages/pkg_resources/__init__.py", line 1104, in obtain
    return installer(requirement)
  File "/usr/local/lib/python2.7/dist-packages/setuptools/command/easy_install.py", line 664, in easy_install
    return self.install_item(spec, dist.location, tmpdir, deps)
  File "/usr/local/lib/python2.7/dist-packages/setuptools/command/easy_install.py", line 694, in install_item
    dists = self.install_eggs(spec, download, tmpdir)
  File "/usr/local/lib/python2.7/dist-packages/setuptools/command/easy_install.py", line 875, in install_eggs
    return self.build_and_install(setup_script, setup_base)
  File "/usr/local/lib/python2.7/dist-packages/setuptools/command/easy_install.py", line 1114, in build_and_install
    self.run_setup(setup_script, setup_base, args)
  File "/usr/local/lib/python2.7/dist-packages/setuptools/command/easy_install.py", line 1100, in run_setup
    run_setup(setup_script, args)
  File "/usr/local/lib/python2.7/dist-packages/setuptools/sandbox.py", line 246, in run_setup
    raise
  File "/usr/lib/python2.7/contextlib.py", line 35, in __exit__
    self.gen.throw(type, value, traceback)
  File "/usr/local/lib/python2.7/dist-packages/setuptools/sandbox.py", line 195, in setup_context
    yield
  File "/usr/lib/python2.7/contextlib.py", line 35, in __exit__
    self.gen.throw(type, value, traceback)
  File "/usr/local/lib/python2.7/dist-packages/setuptools/sandbox.py", line 166, in save_modules
    saved_exc.resume()
  File "/usr/local/lib/python2.7/dist-packages/setuptools/sandbox.py", line 141, in resume
    six.reraise(type, exc, self._tb)
  File "/usr/local/lib/python2.7/dist-packages/setuptools/sandbox.py", line 154, in save_modules
    yield saved
  File "/usr/local/lib/python2.7/dist-packages/setuptools/sandbox.py", line 195, in setup_context
    yield
  File "/usr/local/lib/python2.7/dist-packages/setuptools/sandbox.py", line 243, in run_setup
    DirectorySandbox(setup_dir).run(runner)
  File "/usr/local/lib/python2.7/dist-packages/setuptools/sandbox.py", line 273, in run
    return func()
  File "/usr/local/lib/python2.7/dist-packages/setuptools/sandbox.py", line 242, in runner
    _execfile(setup_script, ns)
  File "/usr/local/lib/python2.7/dist-packages/setuptools/sandbox.py", line 46, in _execfile
    exec(code, globals, locals)
  File "/tmp/easy_install-S9vU03/pycapnp-0.5.5/setup.py", line 168, in <module>
    
  File "/usr/lib/python2.7/distutils/core.py", line 151, in setup
    dist.run_commands()
  File "/usr/lib/python2.7/distutils/dist.py", line 953, in run_commands
    self.run_command(cmd)
  File "/usr/lib/python2.7/distutils/dist.py", line 972, in run_command
    cmd_obj.run()
  File "/usr/local/lib/python2.7/dist-packages/setuptools/command/bdist_egg.py", line 161, in run
    cmd = self.call_command('install_lib', warn_dir=0)
  File "/usr/local/lib/python2.7/dist-packages/setuptools/command/bdist_egg.py", line 147, in call_command
    self.run_command(cmdname)
  File "/usr/lib/python2.7/distutils/cmd.py", line 326, in run_command
    self.distribution.run_command(command)
  File "/usr/lib/python2.7/distutils/dist.py", line 972, in run_command
    cmd_obj.run()
  File "/usr/local/lib/python2.7/dist-packages/setuptools/command/install_lib.py", line 10, in run
    self.build()
  File "/usr/lib/python2.7/distutils/command/install_lib.py", line 111, in build
    self.run_command('build_ext')
  File "/usr/lib/python2.7/distutils/cmd.py", line 326, in run_command
    self.distribution.run_command(command)
  File "/usr/lib/python2.7/distutils/dist.py", line 972, in run_command
    cmd_obj.run()
  File "/tmp/easy_install-S9vU03/pycapnp-0.5.5/setup.py", line 112, in run
    
  File "/tmp/easy_install-S9vU03/pycapnp-0.5.5/buildutils/build.py", line 26, in build_libcapnp
RuntimeError: Make failed
ahmed@ahmed-VirtualBox:~/numenta-apps/htmengine$ 
`