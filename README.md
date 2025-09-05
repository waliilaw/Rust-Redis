# mini redis in rust

a simple redis inspired key value store built in rust.  
it is not production ready but a learning project to explore how databases and servers work under the hood.  

## features

- set a key with a value  
- get the value of a key  
- persistence to disk using an append only log file  
- tcp based server that multiple clients can connect to  

## how it works

when you start the server it listens on a tcp port  
clients can connect and send commands like set and get  
all data is stored in memory using a hashmap  
each set command is also written to a log file so that the state can be rebuilt on restart  

## what you will learn

- how to use tokio for async tcp servers  
- how to parse and handle simple text based protocols  
- how to share state safely between multiple tasks  
- how persistence works in simple databases  

## project status

currently this is a minimal implementation that supports set and get  
more commands like delete and expire can be added in the future  

## running locally

clone the repository  
run `cargo run` to start the server  
connect to it using telnet or netcat and try out commands  

## why this project

redis is a very popular in memory database  
recreating a small part of it in rust is a great way to learn about networking storage and concurrency while also building something practical and familiar
