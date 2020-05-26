## With Unity Inspector
Click on a GameObject and go ahead to the inspector, here in the attached **Model** from your **View Component (which is a Monobeaviour)** you can disable Automatic Model Events by check or uncheck the checkbox.

_**Example:**_

![With Unity Inspector](https://user-images.githubusercontent.com/17724398/82926289-44134d00-9f7f-11ea-9fb3-730b24266dc8.png)

## Programmatically

Override the value of enabledEvents by overriding the `Initialize` method in a **Model** which inherit from **BaseModel**.

_**Example:**_

![Programmatically](https://user-images.githubusercontent.com/17724398/82475700-294b5f00-9acd-11ea-92bc-8c0f46af5178.png)
