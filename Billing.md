HA is not really well suited to handle a billing system. There is no obvious way to support that within the sensor model of HA which only presents real-time data. I.e. how would you know when to read a sensor to create the bill?

It is a better option to use the builtin function in the easee cloud where lists can be downloaded or create a python script that suits your needs.
There is an example script in the pyeasee project [[here|https://github.com/nordicopen/pyeasee/blob/master/examples/user_consumption.py] that can be used as a starting point.
