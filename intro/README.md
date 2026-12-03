# BACKEND ENGINEERING WITH DEV promise 
Why backend?
Because writing client side code with JS only can be powerfull but not in an extend of writing complex tasks.
For example
    -  It has restricted access to local files 
    -  Can't handle complex tasks
    -  Security concerns
## NODE JS
Note that the only things that JS engine can do to a code is the DOM manipulation on HTML elements
#### What is Node.js?
JS has been used inside the browser but with node.js it is now able to run outside the browser(open source)
    - Node.js is open source because its code is publicly available for contribution
    - Cross platform because can used in more than one OS
    - JS runtime env because it allow you to run JS outside of a browser

#### Why Node js
Used to build web servers and APIs that Handle HTTP request as well as web and mobile apps

#### Difference btwn Browser and Nodejs
Browser is designed for frontend web development while Node js is designed for backend (running server side JS) determining the API they offer.

##### globalThis 
This is an object functionality in both browser and Nodejs envs. In browser it is accessed by windows while in node.js is accessed by either global or globalThis. But in node.js global is regarded a legacy API so globalThis is preferably recommended

## Node.js for Backend 
Why would one choose Nodejs for backend development
    - No need of learning a different language for backend and frontend since JS sorts both of that
    - It is free hence budget friendly
    - It has a good archtecture (Has non-blocking and event-driven)
    - Has a large community 
    - npm is its package manager and I bet it has atleast all the packages one might need in 

However, 
    1. It runs a singlr thread (one piece of code at a time). Hence complex computation can result to performance issues.
    This therefore, brought to an introduction to asynchronous programming where complex codes run in the background while the application starts.
    2.  Some npm packages may include vulnerability to ones applications hence it is again key to check for bugs 

## Node js installation 
nvm 