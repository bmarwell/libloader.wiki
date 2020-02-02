# Extraction Process

* How does this libloader extract files found in jar files on the classpath?
* How does it differ from previous implementations?
* When to use a cache?

## Current ideas

* Don't always extract on JVM startup. See #Caching below.

Otherwise:

* Just as `scijava/native-lib-loader`, extract the requested library once from the `.jar` file to a temporary directory and load the shared files.
* There seems to be few complaints. jssc is using it this way: [jssc/SerialNativeInterface.java#L88](https://github.com/java-native/jssc/blob/master/src/java/jssc/SerialNativeInterface.java#L88) 
* If the extraction process involves bigger libraries and JVMs are started more frequently, this becomes a waste of CPU and IO, [as @tresf pointed out](https://github.com/java-native/libloader/issues/4#issuecomment-581005289).
* But remember: Every extraction process is done only once per JVM startup. If your process runs for two hours, there is just one extraction process. If it runs as a service, there is still just one.
* If you start your java programm on events (e.g. mails received every 5 seconds), an extraction process is done for every startup. IO and CPU are wasted every 5 seconds.


## `scijava/native-lib-loader`'s previous extraction process

The extraction process can be found in [scijava/nativelib/BaseJniExtractor.java](https://github.com/scijava/native-lib-loader/blob/master/src/main/java/org/scijava/nativelib/BaseJniExtractor.java). 

Some facts:

* On every VM startup, the classpath is being searched for the library, e.g. `linux_64/libjssc.so` for jssc. See [jssc/SerialNativeInterface.java#L88](https://github.com/java-native/jssc/blob/master/src/java/jssc/SerialNativeInterface.java#L88) how the call is.
* The file is extracted to `$TMP/randomdir`.
* The files remain there and are deleted on exit.

As `.so` files are usually only a few KiB in size, the extraction process and reading (loading) the shared object file doesn't even take a second.

There was no persistence or cache.

## Caching 

### Cache vs TMP

Cache lives longer than temp. Temp us usually used for a directory which could be deleted after system shutdown or even program termination.
A cache can potentially live longer, but files are recreated when needed.

Because of this, using a `.cache` can be a reasonable choice, especially if you need to extract hundreds of Megabytes or you know your cache is faster. 

### Caching as default

Caching seems to be a fine default for scenarios where the JVM is started and terminated every now and then.
The user can delete the cache anytime if he feels he needs to do so.

### Design of cache structure.

#### Base directory

* Linux: `XDG_CACHE_DIR/java.native/libloader`, then `$HOME/.cache/java.native/libloader`.
* MacOS: `~/Library/Caches/java.native/libloader`? Otherwise `$HOME/.cache/java.native/libloader`.
* Windows: `%APPDATA\java.native\libloader`

#### Subriectories

To be designed.

Things to keep in mind:

* We cannot use just the jar file name, because that's not a unique identifier.
* Maybe hash the source path name? jar files won't move that often.
* the arch directory must be part of the path, as someone tools could be started using a 32bit or 64bit JVM.


So maybe: `jarfile-name` `-` `hash(full_path_of_jarfile)` `/` `architecture`

Which would result in:
 `jssc-native-linux-x86_64-64-${fullpathhash}/linux-x86_64-64/libjssc.so`