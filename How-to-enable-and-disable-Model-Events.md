## Enable Model Events
By default `isOnFieldWillUpdateEnabled` and `isOnFieldDidUpdateEnabled` are `true` so if you want to make a field "watchable" you way create a C# property and add to the `set` the method `Set` with is defined in the `BaseModel`.

The `Set` method has a prototype as follows:
```csharp
protected virtual bool Set<T>(ref T field, T value, Expression<Func<T>> property)
```
The first argument `field` store a reference to the actual field, the second argument `value` simply store the new value of the field
and the third argument `property` stands for getting the field name by doing some reflection:
```csharp
string propertyName = ((MemberExpression)property.Body).Member.Name;
```

So you will use `Set` like so:
```csharp
[Serializable]
public class MvcModel : BaseModel 
{ 
  [SerializeField] private int val;

  public int Value 
  {
    get => val;
    set => Set(ref val, value, () => Value);
  }
}
```

## With Unity Inspector
Click on a GameObject and go ahead to the inspector, here in the attached **Model** from your **View Component (which is a Monobeaviour)** you can disable Model Events by check or uncheck checkboxes.

_**Example:**_


![With Unity Inspector](https://user-images.githubusercontent.com/17724398/92740769-4ce92c80-f37e-11ea-99e0-24d6ec4117fb.png)

## Programmatically

Override the value of `isOnFieldWillUpdateEnabled` or `isOnFieldDidUpdateEnabled` by overriding the `Initialize` method in a **Model** which inherit from **BaseModel**.

_**Example:**_

```csharp
[Serializable]
public class MvcModel : BaseModel 
{ 
  [SerializeField] private int val;

  public int Value 
  {
    get => val;
    set => Set(ref val, value, () => Value);
  }

  public override void Initialize() 
  {
    base.Initialize();
    isOnFieldDidUpdateEnabled = false;
    isOnFieldWillUpdateEnabled = false;
  }
}
```
