A few pointers about dependencies for me or, possibly, somebody else reading this.

This is basically the bash history with all of the yum installs, etc. Should be cleaned up.

yum install vim mc git

yum install zlib-devel openssl-devel wget

yum groupinstall "Development Tools" -y

yum install bzip2-devel sqlite-devel libdb-devel ncurses-devel readline-devel

vim /etc/yum.repos.d/oracle-linux-ol9.repo #codebuilder repos and some others been enabled here, replace with sed

yum install bluez-libs-devel expat-devel gdbm-devel gmp-devel libGL-devel libX11-devel libffi-devel libnsl2-devel libtirpc-devel systemtap-sdt-devel tcl-devel tix-devel tk-devel #looks like expat-devel is installed here so it's possible to downgrade it, needs research

yum install lksctp-tools-devel perl-devel perl-FindBin perl-Module-Load-Conditional perl-Test-Simple

#Also I should make sure that either compat-openssl11 is absent in the system, of find a way for openssl11-devel to work with it - however, it will only work for EL9 and not any future release

