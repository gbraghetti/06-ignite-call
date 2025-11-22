# Geral

### Mudanças

A versão do @tanstack/react-query mais atual (5.66.0) tem diferença para a "^4.20.4" que está sendo utilizada na criação do projeto. Por isso alterei a versão pra essa em específico, pra funcionar igual o projeto do Diego.

![alt text](image.png)

### problemas com o Docker

sudo pkill -9 containerd
sudo pkill -9 dockerd
sudo systemctl restart docker

https://chatgpt.com/c/67bc7ecb-1360-8013-872b-133a495b8aee

Lembrar em dar restart no container e não matá-lo

desligar o linux
sudo service docker stop
sudo systemctl stop docker

fora do terminal linux:
wsl --shutdown
