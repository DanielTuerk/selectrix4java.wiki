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
byte address = 10;
FeedbackBlockModule blockModule = device.getFeedbackBlockModule(address, 
                                            address + 2, address + 1);
blockModule.addFeedbackBlockListener(new BlockListener() {
                @Override
                public void trainEnterBlock(int blockNumber, int trainAddress, 
                                            boolean forward) {
                    
                }

                @Override
                public void trainLeaveBlock(int blockNumber, int trainAddress, 
                                            boolean forward) {
                    
                }

                @Override
                public void blockOccupied(int blockNr) {
                    
                }

                @Override
                public void blockFreed(int blockNr) {
                    
                }
});
```