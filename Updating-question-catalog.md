Updated as of 15/02-21
NOTE: Any specific line nubmers can change based on when it was updated!

## Formdef JSON Structure

The formdef json is structured in a way to include categories and questions in separate arrays, but in the same object. This makes reading the file from code easier since its only 1 object to think about.

Here are 2 important variables for sending the catalog:
![App variables](https://user-images.githubusercontent.com/71315940/107940600-c8cc4e00-6f88-11eb-9ba3-9f5c1bb4c34b.png)

`showFormDefSendButton` is used to show/hide the send button (shown at the top of the screen, under the header. Usually its set to false.

`currentFormJSON` is the version of the catalog to send. It's good practice to always create a new json for every version of the catalog.


