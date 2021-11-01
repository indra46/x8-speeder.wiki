I have redhat 8 with kernel 2.4.20 and i made a compilation of squid-2.5.STABLE1 with the following parameters: CC="gcc" \
CFLAGS="-O3 -march=i686 -mcpu=i686 -funroll-
./configure \
--prefix=/usr \
--exec-prefix=/usr \
--bindir=/usr/sbin \
--libexecdir=/usr/lib/squid \
--localstatedir=/var \
--sysconfdir=/etc/squid \
--enable-delay-pools \
--enable-cache-digests \
--enable-poll \
--disable-ident-lookups \
--enable-truncate \
--enable-removal-policies=”heap” \
--enable-auth-modules=”PAM”
--enable-xmalloc-statistics \
--enable-cachemgr-hostname=www \
--enable-linux-netfilter \
--enable-stacktraces

after i made make install, i made my scripts and at this point all work fine.

i start the service y when a try navigate from a client i recive this error:

socket error
(98) address alredy in use

i havent any services in my box, i just have ssh, sunrpc and squid

i try recompiling squid without any parameters and its the same.

i have 1 week try but nothing works, anybody can help me? any idea? pleaseWelcome to the x8-speeder wiki!

=============
troubleshoot
=============
if port are you trying to run it on 3128 is the default

try this
`netstat -a --numeric-ports | grep 3128`

if you still have a trouble, let's find the solution together on [whatsapp web](https://www.mitrapemuda.co.id/wa-web/)

i hope you will be fine
