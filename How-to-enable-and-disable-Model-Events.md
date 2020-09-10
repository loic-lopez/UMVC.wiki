## With Unity Inspector
Click on a GameObject and go ahead to the inspector, here in the attached **Model** from your **View Component (which is a Monobeaviour)** you can disable Model Events by check or uncheck checkboxes.

_**Example:**_


![With Unity Inspector](https://user-images.githubusercontent.com/17724398/92740769-4ce92c80-f37e-11ea-99e0-24d6ec4117fb.png)

## Programmatically

Override the value of `isOnFieldWillUpdateEnabled` or `isOnFieldDidUpdateEnabled` by overriding the `Initialize` method in a **Model** which inherit from **BaseModel**.

_**Example:**_

![Programmatically](https://user-images.githubusercontent.com/17724398/92741108-99346c80-f37e-11ea-9d83-4075f07511c3.png)
