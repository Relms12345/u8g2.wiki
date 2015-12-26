# Rebuild

Rebuilding a all font c code and all font related md files:
```
tools/font/build$ make build1
tools/font/build$ ./build1
tools/font/build$ make build2
tools/font/build$ ./build2
```

The updated font md files will clear the TOC. This has to be rebuild also:
```
tools/mdtoc$ make wiki
```


