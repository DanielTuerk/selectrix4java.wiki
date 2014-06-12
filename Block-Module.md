## Block Module
Use an address of bus 1 for the module:

```java
BlockModule blockModule = device.getBlockModule((byte) 10);
blockModule.addBlockListener(new BlockListener() {
                @Override
                public void blockOccupied(int blockNr) {
                    
                }

                @Override
                public void blockFreed(int blockNr) {
                    
                }
});
```

## Feedback Block Module
Extends the Block Module and receive the decoder informations.
```java
```

Control the block by setting the driving level. Each train entering/exiting will be updated.
```java
```