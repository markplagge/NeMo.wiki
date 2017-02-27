## Build Requirements
CMake >= 2.4 <br />
GCC >= 5.0  <br />


## Build Steps
First clone NeMo into a directory. <br />
`git clone https://github.com/markplagge/NeMo.git` <br />
`cd NeMo` <br />

Next, you will need to either download ROSS separately, or use the submodule function in git: <br />
`git submodule init` <br />
`git submodule update` <br />

If you already downloaded ROSS separately, do the following: <br />
`rm -rf ./ROSS` <br />
`ln -s /path/to/ROSS ./` <br />
Which should create a symbolic link from the downloaded ROSS to the ROSS folder in NeMo <br />

Finally, configure cmake and build NeMo
`mkdir build` <br />
`cd build` <br />
`ARCH=x86_64 CC=mpicc cmake ../` Other options for ARCH include i386 (for 32-bit machines), bgp, and bgq (for blue gene systems) <br />
`make -j 4` <br />


## Run Simple Test
`./NeMo --end=1000` <br />
Runs simple identity matrix workload