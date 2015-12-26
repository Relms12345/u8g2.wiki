
[tocstart]: # (toc start)

  * [Rebuild](#rebuild)

[tocend]: # (toc end)

# Rebuild

Rebuilding a all font c code, font pictures and all font related md files:
```
tools/font/build$ make clean
tools/font/build$ make build1
tools/font/build$ ./build1
tools/font/build$ make clean
tools/font/build$ make build2
tools/font/build$ ./build2
```

The font pictures must be copied manually to the wiki:
```
tools/font/build$ cp *.png ~/git/u8g2.wiki/fntpic/.
```


The updated font md files will clear the TOC. This has to be rebuild also:
```
tools/mdtoc$ make wiki
```


