### Preamble
CoreState file is a dump of the entire core state at a given time. Contents must contain enough data to load and create a new core with a state strictly identical from the core which it originated.

### v 0.1 Format

```
EV:x,y,d
NEXT:n
-
i i i i i i
i i i i i i
i i i i i i
```

### v 0.2 Format

v 0.2 format is based on v 0.1, allowing to add instructionColor information to core state and to execution vectors.

```
EV:x,y,d,c
NEXT:n
-
i i i i i i
i i i i i i
i i i i i i
-
c c c c c c
c c c c c c
c c c c c c
```