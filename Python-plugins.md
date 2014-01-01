# Python 2.7 & 3 plugins

**warning: The two Python plugins need respectively Python 2.7 and Python 3.x binaries to be installed, if the plugin cannot found them, it will fail to load.**

## Files locations
This plugin looks for python files in those locations:

python 2.7
 * $HOME/.pip3line/python27
 * $APP_DIR/plugins/python27
 * $PREFIX/share/pip3line/python27 (UNIX only)

python 3
 * $HOME/.pip3line/python3
 * $APP_DIR/plugins/python3
 * $PREFIX/share/pip3line/python3 (UNIX only)

It will load every file it finds and register them into the transformation list.

Additionally you can add your own files outside these directories, and make them "persistent" within Pip3line. See the transformation called "Python script 2.7/3" for this.

## Python file template

It is relatively simple, as shown in the _extras_ directory.
You just need to implement this function somewhere:

```
#!/usr/bin/env python
#-*- coding: UTF-8 -*-

def pip3line_transform(inputData):
        """ Take a bytearray as input and needs to return a bytearray"""
        # if you need to convert to a Python 'string'
        string = inputData.decode('utf-8')

        # Some code ......

        # just remember to convert it back to a bytearray
        return bytearray(string, 'utf-8')

```

If you want to implement a bi-directional transformation, use the gzip and bz2 examples as a starting point:

```
#!/usr/bin/env python3
#-*- coding: UTF-8 -*-

import gzip

def pip3line_is_two_ways():
        return True

def pip3line_transform(inputData):
        ret = None
        if (Pip3line_INBOUND):
                ret = bytearray(gzip.compress(inputData))
        else:
                ret = bytearray(gzip.decompress(inputData))
        return ret

```

You can also send parameters to the scripts via the gui setting tab:

```
Pip3line_params_names = ["param1", "param2"]

# You need to implement a function with this exact name

def pip3line_transform(inputData):
        string = inputData.decode('utf-8')
        string = string[::-1]

        # if there was parameters defined in the gui,
        # they are accessible as a unicode string dictionary
        print(str(Pip3line_params))

        # just remember to convert it back to a bytearray
        return bytearray(string, 'utf-8')

```
