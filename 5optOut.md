### Standardized Protocol    
     
update this section for the corresponding Task

### Tasks
Lets say there are 4 clients and one server. Clients will be using UDP to broadcast   
  
1. What is the content and format of the client's broadcast message? (if JSON, then the attribute name and value have to be standardized)  
  
      -  The content should help the server to identify the client   
      -  For the server to reply back, the content should contain current IP of the client     
  
2. As it is UDP, the server has to reply back to make sure the client message has received the server. So,the format of the reply message ?
   - A JSON object with attributes Success (true/false), client IP, and Error(if there is one). This could be encrypted as well.   

3. How to ensure secure communication?    

     - The message can be encrypted     
     - Client can authenticate itself to server before sending the relevant information
        - Send a secret encrypted with the server's public key
  
4. How to determine the size of the buffer for receiving message at the server? [__Resolved__] 
      - We can use some large constant buffer size, but if message size exceeds the buffer size, it will be truncated    
  

   
  
### Comments:  
  
   - Please enter the comments here   
  
   - We can use SSH for the authentication of client (have to see whether it is feasible in C++)
    
   - Since most of us have the framework, I don't see much reason to stray from sending a JSON object as a string or byte array over UDP to identify the clients. (Travis)   
  
   - I am unfamiliar with the issue in #4, regarding determining message size. In my program, the receiving function tells how many bytes it read. Is this an issue when not using boost? (Travis)    
     - (Reframed Issue#4) In boost, to determine the buffer size. In your case, we have to use a large buffer in case we try to send files instead of JSON messages in the later phase. (pranay)    
   
   - What type of messages are we trying to communicate? I know we will be using JSON objects during the initial phase but after that. (pranay)
        
     - I believe the scenario he mentioned was for "sensing units" to be relaying data to a centralized database using this framework. So, I believe it would just be sensor data.    
     - Thanks, then we can estimate the maximum size of buffer and use that for receiving JSON messages (I thought, if we send the database files, then estimating the max buffer size will be difficult )   
   
  
  