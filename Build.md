# Root
- assume **ROOT** = c:\dev\slatekit

# Clean
Remove all the temp, target directories
- cd to **ROOT**\src\lib\scala
- sbt clean
- cd to **ROOT**\build
- run slatekit-clean ( removes all the target dirs )

# Build
- cd to **ROOT**\src\lib\scala
- sbt package ( builds all the modules, refer to **ROOT**\src\lib\scala\build.sbt for more info
- 
