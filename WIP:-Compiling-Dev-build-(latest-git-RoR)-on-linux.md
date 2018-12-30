**This is a WIP page documenting the requirements and optional dependencies for compiling the latest Rigs of Rods from git (the dev build).**

Diagram of required ogre dependency:

```
+------------------------------------------------------------------------------------+
|                                                                                    |
|                               Required dependencies                                |
|                               =====================                                |
|                                                                                    |
|   Rigs of Rods cloned from git (including submodules)                              |
|    -Compiled with ROR_USE_ANGELSCRIPT=0                                            |
|    -and modified source                                                            |
|         ^            ^                                                             |
|         |            |                                                             |
|         |            |                                                             |
|         |            |                                                             |
|         |            +-----------+                                                 |
|         |                        |                                                 |
|         |                        |                                                 |
|         |                        |                                                 |
|         |                        +                                                 |
|         |                     MyGui-git-cf86abc685179017859f52f223468d10f8e0442c   |
|         |                        ^                                                 |
|         |                        |                                                 |
|         |                        |                                                 |
|         |                        |                                                 |
|         +---+      +-------------+                                                 |
|             |      |                                                               |
|             |      |                                                               |
|             +      +                                                               |
|            Ogre-1.11.5                                                             |
|             -Compiled with OGRE_RESOURCEMANAGER_STRICT=0                           |
|                                                                                    |
+------------------------------------------------------------------------------------+
```