# Client et serveur TCP / UDP

Clients et serveurs réseau écrits en Python avec le module `socket`, en programmation orientée objet.

## Utilisation

Version TCP, dans deux terminaux :

```bash
cd "TCP Objet"
python tcpserver.py 5000
python tcpclient.py 5000 127.0.0.1 "Bonjour"
```

Version UDP :

```bash
cd "UDP Objet"
python udpserver.py 5000
python udpclient.py 5000 127.0.0.1 "Bonjour"
```

Le serveur prend le port d'écoute en argument. Le client prend le port, l'adresse IP du serveur et le message.
