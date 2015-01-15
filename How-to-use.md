To start the program you just have to run _execute_assym_. All program environment parameters are taken from _multi5.cfg_ file. This file opens in current directory. Also _bessel_zeros.cfg_ file must be in the same directory with configuration one.

To start a few processes you should use _screen_ (http://linux.die.net/man/1/screen).

For automatic research you can use run_research.py Python script. It runs an executable file passed as parameter in all subdirectories of current directory. The script can do it in parallel threads. Number of threads is passed in the second parameter. The syntax is the following:
**python3 run_research.py** _/path/to/executable THREADS_NUM_