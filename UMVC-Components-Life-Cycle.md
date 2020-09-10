## The UMVC Components Life Cycle

### Simple code graph

* **BaseView.Awake()**
  * Call `Controller.Setup()`
     * **Controller.Setup()**
       * Call `ModelProxy<TModel>.Bind()`
       * Call `Model.Initialize()`
* **BaseView.Start()**
  * Call `Controller.LateSetup()`
