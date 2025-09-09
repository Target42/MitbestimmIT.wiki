<img width="756" height="530" alt="image" src="https://github.com/user-attachments/assets/4f95973a-9466-4f0a-b0c9-d307f24048bf" />
<p>
Der Administrator hat zwei wesentliche Aufgaben:

- Anlegen von neuen Wahlen
- Zurücksetzen des Passwortes des Vorsitzenden des Wahlvorstandes
</p>
<p>
Zur verstärkten Sicherheit kann ein TOTP (Timebased One Time Password) aktiviert werden. Dazu muss dann mit einem Authentificator (z.B. google, Microsoft, o.ä) der QR-Code gescannt werden. Dann werden die Aktionen des Administrators nur ausgeführt, wenn der richtige Code eingeben wird. 
</p>
<p>
Für das TOTP muss die Systemzeit sehr genau sein. Mann kann den groben Zeitversatz prüfen. gegen den Authentificator. Die Software versucht die aktuelle Zeit von de.pool.ntp.org zu holen.
</p>
