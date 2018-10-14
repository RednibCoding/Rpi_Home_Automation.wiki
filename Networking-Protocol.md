## Networking Protocol

This describes the concept of network communication bettween the app and the server

---
#### NOT FINAL:
 While we don't reach a stable 1.0 release this can and WILL we changed without announcement


---
#### Technical:
- TCP sockets are used
- Messages are formated as encoded json
- If a client wants Authorisation: Section -> Client Authorisation
- After the client is authorised the client has to encrypt his messages with the servers public key
- The server uses diffrent public and private keys each times
- Client keys should be generated/used device bound. 


- Each REQUEST gets an ANSWER

```
Client                  Server

REQUEST    ----->
           <-----       RESPONSE
```

---
#### Json fields:
Here we define what fields the sent can/must have



##### code
- required: True
- type: int
- content: Defined at Status Codes section

##### error
- required: False
- type: dict
- content: If an error happend this contains 2 fields
- required-dict-fields:
    - msg: Error message which client can display to user
    - type: The exception class name

##### data
- required: False
- type: dict
- content: Data is another dict which will then contain all the values needed

---
#### Status codes:
##### 100 codes (Info-Codes):  
101: Request Authorization\
102: Not Authorised\
103: Authorised
##### 200 codes
##### 300 codes
##### 400 codes (Errors caused by client):
##### 500 codes (Errors caused by server):
---
#### Client Authorisation:
```
Client  ---->   Server
{
    'code': 101,
    'data': {
        'key': CLIENT-PUBLIC-KEY
    }
}
```
If the client is not in trusted clients (They key is used for this)
```
Server  ---->   Client
{
    'code': 102
}
```
if the client is in trusted clients (The key is used for this)
```
Server  ---->   Client
{
    'code': 103,
    'data': {
        'key': SERVER-PUBLIC-KEY
    }
}
```
If the client was in the trusted clients the server will now accept and process the encrypted messaged by the client

---
#### Sending an action to server:
* ###### TODO
