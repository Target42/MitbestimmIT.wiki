
<img width="755" height="528" alt="image" src="https://github.com/user-attachments/assets/3dbffa73-b7c2-451e-9562-bbaefa2742bd" />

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

[Zurück](https://github.com/Target42/MitbestimmIT/wiki/Setup-Port%E2%80%90Check) [Weiter](https://github.com/Target42/MitbestimmIT/wiki/Setup-Datenbank)
