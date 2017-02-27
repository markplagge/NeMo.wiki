## Build Steps

`git clone https://github.com/markplagge/NeMo.git` <br />
`cd NeMo` <br />
`mkdir build` <br />
`cd build` <br />
`ARCH=x86_64 CC=mpicc cmake ../` Other options for ARCH include i386 (for 32-bit machines), bgp, and bgq (for blue gene systems) <br />
`make -j 4` <br />

## Run Simple Test
`./NeMo --end=1000` <br />
Runs simple identity matrix workload