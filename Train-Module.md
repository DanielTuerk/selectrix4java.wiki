Use an address of bus 0 for the decoder:

```java
TrainModule trainModule = device.getTrainModule((byte) 3);
trainModule.setLight(true);
trainModule.setDirection(TrainModule.DRIVING_DIRECTION.FORWARD);
Thread.sleep(1000L);

trainModule.setDrivingLevel(4);
Thread.sleep(2000L);

trainModule.setDrivingLevel(0);
trainModule.setHorn(true);
Thread.sleep(1000L);
trainModule.setHorn(false);

trainModule.setDirection(TrainModule.DRIVING_DIRECTION.BACKWARD);

trainModule.setDrivingLevel(4);
Thread.sleep(2000L);

trainModule.setDrivingLevel(0);
Thread.sleep(1000L);

trainModule.setLight(false);
```

TODO:
* multi addresses
* function mapping and state change (only horn and light working atm)