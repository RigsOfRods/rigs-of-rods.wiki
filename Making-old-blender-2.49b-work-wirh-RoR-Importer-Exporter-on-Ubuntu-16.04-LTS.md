If you have a need to modify existing vehicle/truck and etc content created for RoR, and if you are on Linux Ubuntu here is guide how to make it work blender and RoR addon so you can start importing and exporting vehicles/trucks. 
I could not make RoR addon work on blender 2.49b-py26 due to a bug in python 2.6 instead we will use blender 2.49a py2.5. First step is to install python 2.5 from PPA

`sudo add-apt-repository ppa:fkrull/deadsnakes`

Run Update:

`sudo apt-get update`

Install your flavor:

sudo apt-get install python2.5 python2.5-dev

Than download [blender-2.49b-linux-glibc236-py25-x86_64](https://download.blender.org/release/Blender2.49b/blender-2.49b-linux-glibc236-py25-x86_64.tar.bz2) 
Run it once and after that download addon from [here](https://mega.nz/#!YdA1HYSQ!_7aFlKWAu090P7Z2BANY9TWcKdGgY0F9wF3t3AuiAvE) and place it in /home/user/.blender/scripts/
Now just run blender and go to File->Import->RoR Importer 0 6 7