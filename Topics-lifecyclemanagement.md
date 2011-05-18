Managed classes start and stop when dropwizard services do. The most basic managed class looks like this:

```scala
class MyManagedClass extends Managed {

  override def start() {
    // Do init stuff here and it'll be called on startup
  }

  override def stop() {
    // Do cleanup here
  }
}
```

To add your managed class to your application startup, just add it to your Service configuration like so:

```scala
object MyService extends Service {

  def name = "my service"

  def configure(implicit config: Configuration, environment: Environment) {
    environment.manage(new MyManagedClass)
  }
}
```