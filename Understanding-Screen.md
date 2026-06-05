# Understanding Screen

## Install screen session

Step 1: Login to root.

code: su - root

Step 2: Input code for dowmloading screen session.

code: yum install screen

<img width="1620" height="307" alt="image" src="https://github.com/user-attachments/assets/fd05d2a8-42e9-4880-9296-a092fbe1c9c9" />

<img width="1631" height="577" alt="image" src="https://github.com/user-attachments/assets/fe8399cf-34ee-4aaa-bb60-f91d6e856358" />

## Using screen session

Step 1: Open two terminals.

Step 2: Start new screen session

code: screen -S sch 

[screen -S {give any name of one word}]

<img width="456" height="55" alt="image" src="https://github.com/user-attachments/assets/1448eec3-2f9d-49e0-bea8-c53bb3ed4ce9" />

_**As you can see we have created a screen 9096.sch**_


Step 3: Go to the second terminal set the environment and search for any on going screen.

code: screen -ls

<img width="497" height="231" alt="image" src="https://github.com/user-attachments/assets/73d50ad7-c543-4585-bda3-f23904a0a512" />

As you can see, the screen that we created "9096.sch" is visible. It is **attatched**.

Step 4: Next to view this screen on our 2nd terminal we need to detach it first and then reattach.

Detach code: screen -d 9096.sch

<img width="467" height="155" alt="image" src="https://github.com/user-attachments/assets/e7c32b74-82e8-4ea2-b52f-d3b040b514bb" />

As you can see the screen is detached.

Reattach code: screen -r 9096.sch

<img width="877" height="451" alt="image" src="https://github.com/user-attachments/assets/b510082d-2184-451c-b0ea-2733ab7a9bfc" />

As you can see as soon as we reattach the screen we have the codes that we used in 1st terminal is visible on the 2nd terminal.

## Exit screen session

To exit screen session simply type **"exit"**.

<img width="686" height="215" alt="image" src="https://github.com/user-attachments/assets/900bbfc3-d46a-4156-9c71-5eee2d6b33a0" />

As you can see no screen session is visible.