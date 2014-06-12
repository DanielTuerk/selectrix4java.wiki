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