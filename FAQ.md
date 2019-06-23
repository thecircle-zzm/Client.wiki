In this section we will discuss the most frequently asked questions. This page will be updated over time.
### I have to insert my private key while logging in, where is my key stored?
Your key will never leave your computer, this application stores your key in the browser. It uses something called SessionStorage, which saves anything you want locally and will be destroyed after you close the browser tab. So the private key won't be send over the internet to our server. We use this key only to sign our data.

### What if i use an invalid key?
With every request we have to sent our server, we will send a signature. This signature will be validated by de server before you will receive ANY data. When a key is invalid, the server will send an error our way. When this error is received we will destroy the key which is stored in the SessionStorage and send you straight back to the loginpage. 

### What is used to chat between this application and the phone application?
This application sends chat messages to the back-end by emitting a certain event, which sends the messages back to each person in the chat using Socket.io. If this application recieves a chat by listening to a certain event recieved by the server, it automatically scrolls to the bottom of the chat window, to show the user the new chat message.

### What framework are you using and why?
For this project we are using Angular. In comparison with Vue and React the library is the biggest of the three, but still small in comparison with a regular web page. 
Where Vue and React implement the UI into the component, Angular keeps the UI and component seperated. It is not necesserily a bad decision, it is just a personal preference in our team to keep the UI and component seperated from each other. 
Where our team has more experience with Angular in comparison with Vue and React the decision was easily made. 

### Are we sending data to prevent the server from being stateless?
No, we are not sending information like MAC-adresses or IP's to the API server. All the data we sent to the database is mostly for single use only and won't be saved in a database.

### Are there any improvements for the application?
* Videoplayer: We are currently using FLV.js, unfortunately this videoplayer is very hard to maintain and improving will cause a lot of problems. A new videoplayer must be created which will give us the possibility to create a buffer to the stream. This will hopefully improve the quality and the latency of the stream.