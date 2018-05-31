Gitian Building

In home directory

git clone https://github.com/EuroCentiem/Mintcoin-Desktop-Wallet.git

## Dependencies (make sure this is done in the gitian-builder directory):

mkdir -p inputs; cd inputs/

### Versions used in this release:
 GCC           4.3.3
 OpenSSL       1.0.1f
 Berkeley DB   5.3.21.NC
 Boost         1.58
 miniupnpc     1.9

In directory /gitian-builder/inputs

wget 'http://miniupnp.free.fr/files/download.php?file=miniupnpc-1.9.20140401.tar.gz' -O 'miniupnpc-1.9.20140401.tar.gz'
wget 'http://downloads.sourceforge.net/project/boost/boost/1.58.0/boost_1_58_0.tar.bz2'
wget 'https://www.openssl.org/source/openssl-1.0.1h.tar.gz'
wget 'http://download.oracle.com/berkeley-db/db-5.3.21.NC.tar.gz'


Verify Integrety

  echo "9D1C8A9836AA63E2C6ADB684186CBD4371C9E9DCC01D6E3BB447ABF2D4D3D093  openssl-1.0.1h.tar.gz"  | sha256sum -c
  echo "DB4AFAD0BCB49ED76AC36CC8DED5B1BB893508745A27647C85A858C5D030D5C7  db-5.3.21.NC.tar.gz"    | sha256sum -c
  echo "CD023862AE3882246102594FDA7DC5EFD4FEB2531BF7903ABC62AA02E76193D8  miniupnpc-1.6.20120509.tar.gz"   | sha256sum -c
  echo "36658cb768a54c1d4dec43c3116c27ed893e88b02ecfcb44f2166f9c0b7f2a0d  zlib-1.2.8.tar.gz"      | sha256sum -c
  echo "32c7acf1608b9c8b71b743b9780adb7a7b347563dbfb4a5263761056da44cc96  libpng-1.6.8.tar.gz"    | sha256sum -c
  echo "dfd71487513c871bad485806bfd1fdb304dedc84d2b01a8fb8e0940b50597a98  qrencode-3.4.3.tar.bz2" | sha256sum -c



In directory /gitian-builder

./bin/gbuild ../Mintcoin-Desktop-Wallet/contrib/gitian-descriptors/boost-win32.yml (does work with sudo)
mv build/out/boost-*.zip inputs/

./bin/gbuild ../Mintcoin-Desktop-Wallet/contrib/gitian-descriptors/deps-win32.yml

base-lucid-i386 needed


TKY
MintCoin from-Home

MintCoin version v2.0.3.99-14ad262 (2018-02-17 14:35:38 +0000)
Using OpenSSL version OpenSSL 1.0.2g  1 Mar 2016
Using BerkeleyDB version Berkeley DB 5.3.28: (September  9, 2013)
Startup time: 05/31/18 06:47:49
Default data directory /home/eurocentiem/.MintCoin
Used data directory /home/eurocentiem/.MintCoin
dbenv.open LogDir=/home/eurocentiem/.MintCoin/database ErrorFile=/home/eurocentiem/.MintCoin/db.log
Bound to [::]:12788
Bound to 0.0.0.0:12788
Loading block index...
Opening LevelDB in /home/eurocentiem/.MintCoin/txleveldb
Opened LevelDB successfully
^COpening LevelDB in /home/eurocentiem/.MintCoin/txleveldb
Opened LevelDB successfully
Shutdown requested. Exiting.
Flush(false)
DBFlush(false) ended               0ms
StopNode()
Flushed 0 addresses to peers.dat  1ms
Flush(true)
DBFlush(true) ended               1ms
MintCoin exited

Mintcoin-v2.0.2

MintCoin version v2.0.2.0 (2016-03-02 00:58:36 -0800)
Using OpenSSL version OpenSSL 1.0.1f 6 Jan 2014
Using BerkeleyDB version Berkeley DB 5.3.28: (September  9, 2013)
Startup time: 05/31/18 06:49:49
Default data directory /home/eurocentiem/.MintCoin
Used data directory /home/eurocentiem/.MintCoin
dbenv.open LogDir=/home/eurocentiem/.MintCoin/database ErrorFile=/home/eurocentiem/.MintCoin/db.log
Bound to [::]:12788
Bound to 0.0.0.0:12788
Loading block index...
Opening LevelDB in /home/eurocentiem/.MintCoin/txleveldb
Opened LevelDB successfully
^COpening LevelDB in /home/eurocentiem/.MintCoin/txleveldb
Opened LevelDB successfully
Shutdown requested. Exiting.
Flush(false)
DBFlush(false) ended               1ms
StopNode()
Flushed 0 addresses to peers.dat  3ms
Flush(true)
DBFlush(true) ended               0ms
MintCoin exited

mintcoin-2.0.3

MintCoin version v2.0.3.99-14ad262 (2018-02-17 14:35:38 +0000)
Using OpenSSL version OpenSSL 1.0.2g  1 Mar 2016
Using BerkeleyDB version Berkeley DB 5.3.28: (September  9, 2013)
Startup time: 05/31/18 06:51:10
Default data directory /home/eurocentiem/.MintCoin
Used data directory /home/eurocentiem/.MintCoin
dbenv.open LogDir=/home/eurocentiem/.MintCoin/database ErrorFile=/home/eurocentiem/.MintCoin/db.log
Bound to [::]:12788
Bound to 0.0.0.0:12788
Loading block index...
Opening LevelDB in /home/eurocentiem/.MintCoin/txleveldb
Opened LevelDB successfully
^COpening LevelDB in /home/eurocentiem/.MintCoin/txleveldb
Opened LevelDB successfully
Shutdown requested. Exiting.
Flush(false)
DBFlush(false) ended               0ms
StopNode()
Flushed 0 addresses to peers.dat  5ms
Flush(true)
DBFlush(true) ended               0ms
MintCoin exited
