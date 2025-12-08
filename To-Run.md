You can run the compiler through many ways. 

Navigate to setup.py and run:

### Windows:
```Windows
python setup.py 
```
### Linux/MacOS
```Linux/MacOS
python3 setup.py
```

After this you can run the C+ compiler through the cpc command.

The arguments are:

```Args
cpc [filename.cplus] [Flags: -r -d -c]
```

## Flags:

#### -r:
The -r flag runs the code after it is compiled

#### -d:
The -d flag deletes the compiled file. It can only be passed if the -r flag is passed. It will run the program, and when it finishes, deletes it.

#### -c:
The -c flag stops after it is translated into C. It does not compile it and only gives you the output as a C file.