# Dependencies

This code requires python3.

Most dependcies should be gathered by setup.py.

The parameterisation code currently used for fun is here:

`wget https://bitbucket.org/iamholger/pyrapp/downloads/pyrapp-0.6.5.tar.gz`

`tar xzf pyrapp-0.6.5.tar.gz`

`cd pyrapp-0.6.5`

`pip3 install . --user`

# Installation
Check out repo and do

`pip3 install . --user`

# Running the toy

`tuning-toy --plottoy -n 100`

or

`mpirun -np 8 tuning-toy --plottoy -n 1000 -c mad -t 68.8`


# Results

The script will produce plots similar to those:
![](http://home.fnal.gov/~hschulz/supercool-20-mad.png-000001.png)
![](http://home.fnal.gov/~hschulz/toy6_summary.png-000001.png)