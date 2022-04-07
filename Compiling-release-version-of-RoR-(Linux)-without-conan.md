First we need to get dependencies compiled

`git clone https://github.com/RigsOfRods/ror-dependencies`

`cd ror-dependencies`

`cmake -DCMAKE_BUILD_TYPE=RelWithDebInfo ./`

or

`cmake -DCMAKE_BUILD_TYPE=Release ./`

`make -j8`

after that we need to clone ror it self

`git clone --recursive https://github.com/RigsOfRods/rigs-of-rods`

`cd rigs-of-rods`

`cmake -DCMAKE_PREFIX_PATH=~/ror-dependencies/Dependencies_Linux/ -DCMAKE_BUILD_TYPE=Release -DUSE_PACKAGE_MANAGER=OFF ./`

`make -j8`

and thats it
