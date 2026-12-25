You don't have to build anything to use the patch. The release zip and the `custom/` folder in the repo hold the compiled `cpvc-bridge.jar` and `cpvc-cover-elf`, together with the menu and the scripts. This page is only for building it yourself.

**Toolchain.** The same one as [luka-dev/mib2q-carplay-rgi](https://github.com/luka-dev/mib2q-carplay-rgi), so start there: Zulu JDK 8 (`zulu8.78.0.19-ca-jdk8.0.412`) with the `jclFoundation11.jar` and `j9jce.jar` stubs as boot class path and `-source 1.4 -target 1.4`.

**Your own HMI.** The stock jars are not in the repo. The few stock classes in `src/java/de/vw` are modified copies, see License in the README. Convert `MIBHMI.jxe` and `tsd.mibstd2.hmi.v2.jxe` from your unit with [luka-dev/jxe2jar](https://github.com/luka-dev/jxe2jar) and compile `src/java` against both jars. Pack the result as `cpvc-bridge.jar`.

```text
javac -source 1.4 -target 1.4 -encoding UTF-8 -bootclasspath jclFoundation11.jar;j9jce.jar -classpath MIBHMI.jar;tsd.mibstd2.hmi.v2.jar -d out <all .java files in src/java>
```

On Linux use `:` instead of `;` in the class paths.

- every class must be major version 48 or lower
- the classes in `src/java/de/vw` are complete copies of stock classes, so a build against a very different HMI can produce classes that don't fit. Compare with your stock classes first
- the released jar is built against H29.344.66 and fits H29.319 too (checked against dumps), see [Firmware and PQ](https://github.com/xPaiiN/mst2-carplay-vc/wiki/Firmware-and-PQ)

**Cover helper.** `src/cover/cpvc-cover-elf.c` is plain C plus POSIX, built with the QNX 6.5.0 SDP for ARMv7 little endian. No libraries beyond libc.

```text
arm-unknown-nto-qnx6.5.0eabi-gcc -mcpu=cortex-a8 -O2 -o cpvc-cover-elf cpvc-cover-elf.c
```

**Scripts and menu.** `custom/greenmenu/` holds the GEM menu and the six shell scripts. They run as they are. `.sh` files must keep LF line endings, the repo's `.gitattributes` takes care of that.
