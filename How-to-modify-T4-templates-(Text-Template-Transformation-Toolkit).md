## Introduction

Text Template Transformation Toolkit is a free and open-source template based text generation framework included with Visual Studio.

Ref: **[Text Template Transformation Toolkit](https://en.wikipedia.org/wiki/Text_Template_Transformation_Toolkit)**

_**Example:**_
An example of a T4 template (**Controller.tt template**):

![Controller template](https://user-images.githubusercontent.com/17724398/82991265-b296f000-9ffd-11ea-8352-5d66f0631750.png)

## Requirements

* Visual Studio
* UMVC.Core project

You can download Visual Studio Community for free here: **[Visual Studio Studio Download](https://visualstudio.microsoft.com/fr/vs/community/)**

## How to?

Open **UMVC.Core.sln** and open the **Template** project, here lives the .tt files templates.

![Templates](https://user-images.githubusercontent.com/17724398/82990970-42886a00-9ffd-11ea-8998-1861370bf9b5.png)

**For example change ModelTemplate.tt by adding a field:**

![Add field to ModelTemplate](https://user-images.githubusercontent.com/17724398/82992224-22f24100-9fff-11ea-89bd-321401ec0f41.png)

To apply changes go ahead to **Build > Transform All T4 Templates**, this will launch transformation of T4 templates:

![Transform All T4 Templates](https://user-images.githubusercontent.com/17724398/82992519-8f6d4000-9fff-11ea-969d-aaf17ef55bfc.png)

**Giving the build output as follows:**

![Output](https://user-images.githubusercontent.com/17724398/82992659-bdeb1b00-9fff-11ea-9ccd-1d99f9984c22.png)



