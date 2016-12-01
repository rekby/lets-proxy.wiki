# Versions
## Current

for >= v0.11:

v0.x.y.z
* when bugfix only: z++
* when add new feauture, backward compatible: y++, z = 0
* when make any backward incompatible changes: x++, y = 0, z = 0

**Backward compatible mean**: program may start with old keys and will accept same connections as previous version.
Now backward compatible doesn't mean any format of certificate storage, folder structure inside folders, dedicated for program by keys or default (now - certificates folder), log formats, count or external requests, extend accepted connections (accept connections, which didn't accept with previous version) and so on.

## OLD:
for <= v0.10.2:

v0.x.y
* when add new feauture: x++ and y = 0
* when bugfix only: y++