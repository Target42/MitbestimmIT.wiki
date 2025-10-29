**Anmeldung**

<img width="257" height="283" alt="image" src="https://github.com/user-attachments/assets/ca8316df-f6ea-4754-ab8d-1b6c7c76b7a4" />

Die Logins für dieses Programm sind getrennt von der normalen Firmen-IT. Der Wahlvorstand trägt die nötigen Daten ein, für die PErsonen, die einen Zugang zu dem System brauchen.


**Aufbau Verbindungsinformation**
Die Serveradresse wird vom Wahlvorstand oder der IT bekannt gegeben. Sie besteht aus 3 Teilen:

- Protokoll
    - ds : Die schnellste und kleinste Datenübertragung
    - http: Die Daten werden über HTTP versendet, der Inhalt ist trotzdem verschlüsselt.
    - https: Die Verbindung, mit der die Daten versendet werden, ist zusätzlich verschlüsselt. 
- Servername
- Port (wird mitgeteilt)
    - 221 : typischerweise für das DS Protokoll
    - 8080 : für HTTP
    - 8081 : für HTTPS

