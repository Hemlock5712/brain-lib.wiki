BrainLib provides a common interface for Falcon500 motors, as well as NEOs and NEO 550s.

When these motors are created, use a the `GrayFalcon500` and `GraySparkMAX` classes instead, which provide utility functions for making sure common functions can be written the same way. They also implement the `IGrayMotorController` interface, allowing for both motor types to be passed into any subsystem.

## Creating Motors

### Falcon500

```java
IGrayMotorController motor = new GrayFalcon500(5, "flywheel"); // Creates a Falcon500 with CAN id 5, on the CANivore named "flywheel"
```

### Spark MAX

```java
IGrayMotorController motor = new GraySparkMAX(5); // Creates a Spark Max with CAN id 5
```