When "**MongoDB won't start after server crash**", following steps can recover it:

```
wynn@wynn:/mnt/product/bin$ mongo
MongoDB shell version: 2.6.12
connecting to: test
2018-04-11T17:10:25.536+0800 warning: Failed to connect to 127.0.0.1:27017, reason: errno:111 Connection refused
2018-04-11T17:10:25.537+0800 Error: couldn't connect to server 127.0.0.1:27017 (127.0.0.1), connection attempt failed at src/mongo/shell/mongo.js:146
exception: connect failed
```

wynn@wynn:/mnt/product/bin$ `sudo -u mongodb mongod --repair --dbpath /var/lib/mongodb/`
```
[sudo] password for wynn: 
2018-04-11T17:10:33.900+0800 
2018-04-11T17:10:33.907+0800 warning: 32-bit servers don't have journaling enabled by default. Please use --journal if you want durability.
2018-04-11T17:10:33.907+0800 
2018-04-11T17:10:33.924+0800 [initandlisten] MongoDB starting : pid=3281 port=27017 dbpath=/var/lib/mongodb/ 32-bit host=wynn
2018-04-11T17:10:33.928+0800 [initandlisten] 
2018-04-11T17:10:33.929+0800 [initandlisten] ** NOTE: This is a 32 bit MongoDB binary.
2018-04-11T17:10:33.929+0800 [initandlisten] **       32 bit builds are limited to less than 2GB of data (or less with --journal).
2018-04-11T17:10:33.929+0800 [initandlisten] **       Note that journaling defaults to off for 32 bit and is currently off.
2018-04-11T17:10:33.931+0800 [initandlisten] **       See http://dochub.mongodb.org/core/32bit
2018-04-11T17:10:33.931+0800 [initandlisten] 
2018-04-11T17:10:33.931+0800 [initandlisten] db version v2.6.12
2018-04-11T17:10:33.931+0800 [initandlisten] git version: d73c92b1c85703828b55c2916a5dd4ad46535f6a
2018-04-11T17:10:33.931+0800 [initandlisten] build info: Linux ip-10-45-196-214 2.6.18-194.el5xen #1 SMP Tue Mar 16 22:08:06 EDT 2010 i686 BOOST_LIB_VERSION=1_49
2018-04-11T17:10:33.931+0800 [initandlisten] allocator: system
2018-04-11T17:10:33.938+0800 [initandlisten] options: { repair: true, storage: { dbPath: "/var/lib/mongodb/" } }
2018-04-11T17:10:33.995+0800 [initandlisten] repairDatabase homepage
2018-04-11T17:10:33.995+0800 [initandlisten] allocating new ns file /var/lib/mongodb/_tmp_repairDatabase_0/homepage.ns, filling with zeroes...
2018-04-11T17:10:34.211+0800 [FileAllocator] allocating new datafile /var/lib/mongodb/_tmp_repairDatabase_0/homepage.0, filling with zeroes...
2018-04-11T17:10:34.211+0800 [FileAllocator] creating directory /var/lib/mongodb/_tmp_repairDatabase_0/_tmp
2018-04-11T17:10:34.213+0800 [FileAllocator] done allocating datafile /var/lib/mongodb/_tmp_repairDatabase_0/homepage.0, size: 64MB,  took 0.001 secs
2018-04-11T17:10:34.286+0800 [initandlisten] repairDatabase pcmd
2018-04-11T17:10:34.287+0800 [initandlisten] allocating new ns file /var/lib/mongodb/_tmp_repairDatabase_0/pcmd.ns, filling with zeroes...
2018-04-11T17:10:34.390+0800 [FileAllocator] allocating new datafile /var/lib/mongodb/_tmp_repairDatabase_0/pcmd.0, filling with zeroes...
2018-04-11T17:10:34.391+0800 [FileAllocator] creating directory /var/lib/mongodb/_tmp_repairDatabase_0/_tmp
2018-04-11T17:10:34.400+0800 [FileAllocator] done allocating datafile /var/lib/mongodb/_tmp_repairDatabase_0/pcmd.0, size: 64MB,  took 0.004 secs
2018-04-11T17:10:34.510+0800 [initandlisten] warning Listener::getElapsedTimeMillis returning 0ms
2018-04-11T17:10:34.612+0800 [initandlisten] warning Listener::getElapsedTimeMillis returning 0ms
2018-04-11T17:10:34.771+0800 [initandlisten] warning Listener::getElapsedTimeMillis returning 0ms
2018-04-11T17:10:34.905+0800 [initandlisten] warning Listener::getElapsedTimeMillis returning 0ms
2018-04-11T17:10:35.078+0800 [initandlisten] warning Listener::getElapsedTimeMillis returning 0ms
2018-04-11T17:10:35.309+0800 [initandlisten] warning Listener::getElapsedTimeMillis returning 0ms
2018-04-11T17:10:35.515+0800 [initandlisten] warning Listener::getElapsedTimeMillis returning 0ms
2018-04-11T17:10:35.519+0800 [FileAllocator] allocating new datafile /var/lib/mongodb/_tmp_repairDatabase_0/pcmd.1, filling with zeroes...
2018-04-11T17:10:35.617+0800 [FileAllocator] done allocating datafile /var/lib/mongodb/_tmp_repairDatabase_0/pcmd.1, size: 128MB,  took 0.098 secs
2018-04-11T17:10:35.793+0800 [initandlisten] warning Listener::getElapsedTimeMillis returning 0ms
2018-04-11T17:10:35.954+0800 [initandlisten] warning Listener::getElapsedTimeMillis returning 0ms
2018-04-11T17:10:36.152+0800 [initandlisten] warning Listener::getElapsedTimeMillis returning 0ms
2018-04-11T17:10:36.351+0800 [initandlisten] warning Listener::getElapsedTimeMillis returning 0ms
2018-04-11T17:10:36.575+0800 [initandlisten] warning Listener::getElapsedTimeMillis returning 0ms
2018-04-11T17:10:36.743+0800 [initandlisten] warning Listener::getElapsedTimeMillis returning 0ms
2018-04-11T17:10:36.948+0800 [initandlisten] warning Listener::getElapsedTimeMillis returning 0ms
2018-04-11T17:10:37.170+0800 [initandlisten] warning Listener::getElapsedTimeMillis returning 0ms
2018-04-11T17:10:37.356+0800 [initandlisten] warning Listener::getElapsedTimeMillis returning 0ms
2018-04-11T17:10:37.558+0800 [initandlisten] warning Listener::getElapsedTimeMillis returning 0ms
2018-04-11T17:10:37.852+0800 [initandlisten] warning Listener::getElapsedTimeMillis returning 0ms
2018-04-11T17:10:38.050+0800 [initandlisten] warning Listener::getElapsedTimeMillis returning 0ms
2018-04-11T17:10:38.306+0800 [initandlisten] warning Listener::getElapsedTimeMillis returning 0ms
2018-04-11T17:10:38.627+0800 [FileAllocator] allocating new datafile /var/lib/mongodb/_tmp_repairDatabase_0/pcmd.2, filling with zeroes...
2018-04-11T17:10:38.645+0800 [FileAllocator] done allocating datafile /var/lib/mongodb/_tmp_repairDatabase_0/pcmd.2, size: 256MB,  took 0.017 secs
2018-04-11T17:10:38.646+0800 [initandlisten] warning Listener::getElapsedTimeMillis returning 0ms
2018-04-11T17:10:38.779+0800 [initandlisten] warning Listener::getElapsedTimeMillis returning 0ms
2018-04-11T17:10:38.921+0800 [initandlisten] warning Listener::getElapsedTimeMillis returning 0ms
2018-04-11T17:10:39.122+0800 [initandlisten] warning Listener::getElapsedTimeMillis returning 0ms
2018-04-11T17:10:39.306+0800 [initandlisten] warning Listener::getElapsedTimeMillis returning 0ms
2018-04-11T17:10:39.474+0800 [initandlisten] warning Listener::getElapsedTimeMillis returning 0ms
2018-04-11T17:10:39.661+0800 [initandlisten] warning Listener::getElapsedTimeMillis returning 0ms
2018-04-11T17:10:39.788+0800 [initandlisten] warning Listener::getElapsedTimeMillis returning 0ms
2018-04-11T17:10:39.971+0800 [initandlisten] warning Listener::getElapsedTimeMillis returning 0ms
2018-04-11T17:10:40.158+0800 [initandlisten] warning Listener::getElapsedTimeMillis returning 0ms
2018-04-11T17:10:40.343+0800 [initandlisten] warning Listener::getElapsedTimeMillis returning 0ms
2018-04-11T17:10:40.534+0800 [initandlisten] warning Listener::getElapsedTimeMillis returning 0ms
2018-04-11T17:10:40.706+0800 [initandlisten] warning Listener::getElapsedTimeMillis returning 0ms
2018-04-11T17:10:40.918+0800 [initandlisten] warning Listener::getElapsedTimeMillis returning 0ms
2018-04-11T17:10:41.133+0800 [initandlisten] warning Listener::getElapsedTimeMillis returning 0ms
2018-04-11T17:10:41.341+0800 [initandlisten] warning Listener::getElapsedTimeMillis returning 0ms
2018-04-11T17:10:41.468+0800 [initandlisten] warning Listener::getElapsedTimeMillis returning 0ms
2018-04-11T17:10:41.641+0800 [initandlisten] warning Listener::getElapsedTimeMillis returning 0ms
2018-04-11T17:10:41.849+0800 [initandlisten] warning Listener::getElapsedTimeMillis returning 0ms
2018-04-11T17:10:41.972+0800 [initandlisten] warning Listener::getElapsedTimeMillis returning 0ms
2018-04-11T17:10:42.013+0800 [FileAllocator] allocating new datafile /var/lib/mongodb/_tmp_repairDatabase_0/pcmd.3, filling with zeroes...
2018-04-11T17:10:42.028+0800 [FileAllocator] done allocating datafile /var/lib/mongodb/_tmp_repairDatabase_0/pcmd.3, size: 512MB,  took 0.015 secs
2018-04-11T17:10:42.029+0800 [initandlisten] ERROR:   mmap() failed for /var/lib/mongodb/_tmp_repairDatabase_0/pcmd.3 len:536870912 errno:12 Cannot allocate memory
2018-04-11T17:10:42.029+0800 [initandlisten] ERROR: mmap failed with out of memory. You are using a 32-bit build and probably need to upgrade to 64
2018-04-11T17:10:42.207+0800 [initandlisten] cleaning up failed repair db: pcmd path: /var/lib/mongodb/_tmp_repairDatabase_0
2018-04-11T17:10:42.481+0800 [initandlisten] exception in initAndListen: 10084 can't map file memory - mongo requires 64 bit build for larger datasets, terminating
2018-04-11T17:10:42.481+0800 [initandlisten] dbexit: 
2018-04-11T17:10:42.481+0800 [initandlisten] shutdown: going to close listening sockets...
2018-04-11T17:10:42.482+0800 [initandlisten] shutdown: going to flush diaglog...
2018-04-11T17:10:42.482+0800 [initandlisten] shutdown: going to close sockets...
2018-04-11T17:10:42.482+0800 [initandlisten] shutdown: waiting for fs preallocator...
2018-04-11T17:10:42.482+0800 [initandlisten] shutdown: closing all files...
2018-04-11T17:10:42.498+0800 [initandlisten] closeAllFiles() finished
2018-04-11T17:10:42.500+0800 [initandlisten] shutdown: removing fs lock...
2018-04-11T17:10:42.500+0800 [initandlisten] dbexit: really exiting now
```

```
wynn@wynn:/mnt/product/bin$ sudo service mongod start
mongod start/running, process 3297
```

```
wynn@wynn:/mnt/product/bin$ mongo
MongoDB shell version: 2.6.12
connecting to: test
Server has startup warnings: 
2018-04-11T17:10:51.833+0800 [initandlisten] 
2018-04-11T17:10:51.833+0800 [initandlisten] ** NOTE: This is a 32 bit MongoDB binary.
2018-04-11T17:10:51.833+0800 [initandlisten] **       32 bit builds are limited to less than 2GB of data (or less with --journal).
2018-04-11T17:10:51.833+0800 [initandlisten] **       Note that journaling defaults to off for 32 bit and is currently off.
2018-04-11T17:10:51.833+0800 [initandlisten] **       See http://dochub.mongodb.org/core/32bit
2018-04-11T17:10:51.833+0800 [initandlisten] 
> 
```