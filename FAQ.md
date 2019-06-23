In this section we will discuss the most frequently asked questions.

# Account questions
## How do I create an account?
Unfortunately, it is not possible to create an account by yourself. We do not value your privacy, and therefore it is only possible to create an account by contacting our support. Once contacted, we will create an account for you. We will send you the username, streaming key and a private key via an USB-Stick. 

## How do I get my streaming key?
You will receive your streaming key when you receive your account information.

## Help, someone stole my streaming key. What do I have to do now?
Oh no, you can never stream again!!! Just kidding, contact our support and we will be able to assist you in solving the situation.

# Technical questions
All of our API routes are protected via a middleware. Our API will only accept incoming GET requests if you have a valid signature (signed via your private key) and username in the header. We will be able to determine if you are really you, via this information. We will not explain how this secret process works, since dangerous people might be reading this information as well. 

## API Streaming information
You are only able to stream via your hashed streaming key. You can GET your hashed streaming key via the following request. 
`
Endpoint: /api/stream/<username>
`
If your information is valid. You will receive the following response:
```
{ username: user.username,
  streamingKey: _streamingKey_, 
  streaming:{
              protocol: "rtmp",
              domain: _serverAddress_,
              port: 1935,
              appName: "live",
              streamName: _streamingKey_
            },
   chats:   {
             protocol: "http",
             domain: _serverAddress_,
             port: 5000,
             room: _streamingKey_
            }
   }
}
```