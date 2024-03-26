# TaskList

## Usage

```java
public class Robot extends TimedRobot {
    public static final XboxController m_Controller = new XboxController(0);
    public static TaskList list;

    @Override
    public void robotInit() {
        list = new TaskList();
    }

    @Override
    public void robotPeriodic() {
        list.execute();
        if (m_Controller.getBButtonPressed()) {
            list = new TaskList(
                    SpinUpShooters(),
                    EjectNote(),
                    StopMotors());
        }
    }

    public static Task SpinUpShooters() {
        return new Task(() -> {
            if (shooters.getEncoder().getVelocity() < 4300) { // spin up shooters to 4300 rpm
                shooters.set(1);
                return false;
            }
            return true;
        });
    }

    public long startTime = 0;

    public static Task EjectNote() {
        return new Task(() -> {
            startTime = Clock.systemUTC().millis();
        }, () -> {
            if (Clock.systemUTC().millis() - startTime < 1500) { // run intake outwards for 1.5 seconds
                intake.set(-1);
                return false;
            }
            return true;
        });
    }

    public static Task StopMotors() {
        return new Task(() -> {
            intake.set(0); // set motors to 0 only once
            shooters.set(0);
        }, () -> true);
    }
}
```