In this section we will discuss the most frequently asked questions.

# Account questions
## 1.1 How do I create an account?
Unfortunately, it is not possible to create an account by yourself. We do not value your privacy, and therefore it is only possible to create an account by contacting our support. Once contacted, we will create an account for you. We will send you the username, streaming key and a private key via an USB-Stick. 

## 1.2 If I am not able to create an account, how do I get my streaming key?
You will receive your streaming key when you receive your account information.

## 1.3 Help, someone stole my streaming key. What do I have to do now?
Oh no, you can never stream again!!! Just kidding, contact our support and we will be able to assist you in solving the situation.

# Technical questions
All of our API routes are protected via a middleware. Our API will only accept incoming GET requests if you have a valid signature (signed via your private key) and username in the header. We will be able to determine if you are really you, via this information. We will not explain how this secret process works, since dangerous people might be reading this information as well. 

## 2.1 User information
You are only able to stream via your hashed streaming key. You can GET your hashed streaming key via the following request. 

```
Method: GET
Endpoint: /api/user/<username>
```

If your information is valid. You will receive the following response:
```
{ username: <username>,
  streamingKey: <streamingKey>, 
  streaming:{
              protocol: "rtmp",
              domain: <serverAddress>,
              port: 1935,
              appName: "live",
              streamName: <streamingKey>
            },
   chats:   {
             protocol: "http",
             domain: <serverAddress>,
             port: 5000,
             room: <streamingKey>
            }
   }
}
```

## 2.2 Viewers information
Our API is also able to display the amount of viewers from a specific stream via the sessionId. You can GET the information via the following request:
```
Method: GET
Endpoint: /api/stream/<sessionId>
```
The response will be as followed:

```
{
  viewercount: <viewers>
}
```

## 2.3 Streams information
It is also possible to `GET` all streams via our API. You can retrieve this information via the following request:
```
Method: GET
Endpoint: /api/stream/
```