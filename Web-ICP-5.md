# NAME       :- Sai Krishna Chilukuri
# Class ID   :- 7
# Student ID :- 16279791

# In Class Programming(ICP)

## To-do application:
We have to develop a todo list application

## Count down timer:
We have to develop a basic countdown timer application using Angular (not AngularJS)elements which are discussed and used in Use Case. The objective of Countdown Timer is to provide a continuously decrementing display of the months, days, hours, minutes, and seconds to a user entered event. If possible, combine both the To-do and Countdown Timer in a single application.

## Source Code:
* Initially i have installed node.js and angular as mentioned then i have created a new project named ICP 5 and created a new component 'todos' using the 
  'ng generator component ' and added the component created to the root using the selector of the component. I have combined both the applications and 
  built them as a single application and below is the source code for it.
* For the To-do application we need to specify the task to be completed and the time to be completed in and we need to save the task. Then all these 
  saved tasks will appear in a array of tasks. We can add any number of tasks or delete them using the selective options.
* In the countdown timer task user enters a specific date and then using the date function of the javascript we calculate the difference between user 
  specified date and today's date and split the difference between these two days into days, hours, minutes and seconds.
* The todos.html file contains the html for both the application and todos.css contains the css. todos.ts is the typescrpt file which describes the 
  behavior of the application. It contains functions for the operations performed in the application such as: savetimer, savetodo, removetodo, 
  toogletodocomplete, getcountdown.
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/ICP%205/Documentation/todoshtml1.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/ICP%205/Documentation/todoshtml2.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/ICP%205/Documentation/todoscss1.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/ICP%205/Documentation/todoscss2.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/ICP%205/Documentation/specs.ts.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/ICP%205/Documentation/todosts1.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/ICP%205/Documentation/todosts2.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/ICP%205/Documentation/todosts3.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/ICP%205/Documentation/apphtml.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/ICP%205/Documentation/appmodule.png?raw=true)
![](https://github.com/CHSK009/Web-and-Mobile-Programming/blob/master/ICP%205/Documentation/output.png?raw=true)
