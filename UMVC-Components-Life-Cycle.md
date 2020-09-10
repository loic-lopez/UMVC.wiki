## The UMVC Components Life Cycle

### Simple code graph

* **BaseView.Awake()**
  * Call `Controller.Setup()`
     * **Controller.Setup()**
       * Call `Model.Initialize()`
       * Call `this.SubscribeEvents()` # this will bind Model events (`RaiseOnFieldWillUpdate` and `RaiseOnFieldDidUpdate`)
* **BaseView.Start()**
  * Call `Controller.LateSetup()`
* **BaseView.OnDisable()**
  * Call `Controller.Shutdown()` # this will unbind Model events (`RaiseOnFieldWillUpdate` and `RaiseOnFieldDidUpdate`)
* **BaseView.OnEnable()**
  * Call `Controller.Setup()` # called if the controller has not been set up before
