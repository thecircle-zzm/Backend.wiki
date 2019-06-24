In this section we will discuss the most frequently asked questions.

# Account questions
## How do I create an account?
Unfortunately, it is not possible to create an account by yourself. We do not value your privacy, and therefore it is only possible to create an account by contacting our support. Once contacted, we will create an account for you. We will send you the username, streaming key and a private key via a USB thumbdrive. 

## If I am not able to create an account, how do I get my streaming key?
You will receive your streaming key when you receive your account information.

## Help, someone stole my streaming key. What do I have to do now?
Oh no, you can never stream again!!! Just kidding, contact our support and we will be able to assist you in solving the situation.


# Questions about the architecture and design

## Why Node.js?
Node.js has a lot of packages that are able to offer us a framework and stable functionality. There are a lot of key packages that are used on the backend.

## Why Express.js?
Express.js is able to offer us a low-weight, flexible web application. Express is also scalable, and is one of the best, if not the best, Node.js package. We will be able to use the other Node packages without experiencing any issues.

## Why Node Media Server?
Streaming video and audio is one of the key elements of our application. Node Media Server is easy to setup and configure. RTMP (the protocol that is used for streaming) is also very 'basic'. The great thing about Node Media Server is that you are able to stream within 5 minutes after configuring your server.

## Why Socket.IO?
Socket.IO allows us to work with web sockets. Web sockets might be 'outdated', but the cool thing about web sockets via Socket.IO, is that we are able to open new web sockets with the same client, without experiencing any issues at all. In theory, we can have an unlimited amount of web sockets and chat rooms.

## Why RTMP?
RTMP is an old protocol that has been proven true over many years, initially developed by Macromedia it is flash-based. The main reason for choosing RTMP is that it's possible to stream low-latency (about 4 seconds delay) video with great quality! It's also possible to view the flv stream in an HTML5 player using blob! We also had the requirement to have no data loss, this is where RTMP shines since it runs over TCP.

## Are there any bottlenecks with the current architecture and design?
Unfortunately, yes. The bitrate is currently not locked. A user is able to use any bitrate he/she wants. This is something that might cause issues in the future, since it isn't very scalable. 

## What are the recommended system specifications?
We were able to stream 50 different streams, with 50 viewers on each client, so a total of 2500 unique users (yes, that is right, **2500** users, on the most basic server in existence). Our project has been hosted on a 1GB RAM, 25GB HDD, 1 Core server. Perhaps that you will be able to run this project on your Smart Toaster in the future.  