# Dependencies

This code requires python3.

Most dependcies should be gathered by setup.py.

The parameterisation code currently used for fun is here:

`wget https://bitbucket.org/iamholger/pyrapp/downloads/pyrapp-0.6.5.tar.gz`

`tar xzf pyrapp-0.6.5.tar.gz`

`cd pyrapp-0.6.5`

`pip3 install . --user`

# Installation
Check out repo and to
`pip3 install . --user`

# Running the toy

`tuning-toy -p -n 100`

or

`mpirun -np 8 tuning-toy -p -n 1000`
`
