# Client
### Connect
Metod för att ansluta klienten och servern

### Crypt
Skickar meddelande och nyckel till servern som sedan krypterar det.
Returnerar sedan det krypterade meddelandet

### OpenFile
Hämtar en textfil som ska krypteras och sparar texten i en string som returneras.

# Controller
### Controller
Klass constructor

### CryptListener/ConnectListener/OpenListener
Eventlisteners för knapparna

# GUI
### getGUI
Returnerar GUI

### addCryptListener/addConnectListener/addCryptListener
Kopplar knapparna till eventlisteners

### getIp
Returnerar ip från Ip textfield

### getPort
Returnerar port från Port textfield

### getMsg
Returnerar texten från msg textfield

### getKey
Returnerar nyckeln från key textfield

### setCryptArea
Sätter text på cryptArea textfield

### setMsgArea
Sätter text på msgArea textfield

