# SETUP
- assume Java 8 is installed
- assume Scala 2.11 is installed
- assume Sbt 0.13.x is installed
- assume source **ROOT** = c:\dev\slatekit 

# Clean
Remove all the temp, target directories
- cd to **ROOT**\src\lib\scala
- sbt clean
- cd to **ROOT**\build
- run slatekit-clean ( removes all the target dirs )

# Build
- cd to **ROOT**\src\lib\scala
- update version number in build.sbt **version := "1.4.1"**
- sbt package ( builds all the modules, refer to **ROOT**\src\lib\scala\build.sbt for more info
- cd to **ROOT**\build
- run slate-copy (copyies all the jars to **ROOT**\build\lib\{RELEASE}

