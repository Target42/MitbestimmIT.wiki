
<img width="756" height="530" alt="image" src="https://github.com/user-attachments/assets/3fcb6463-4086-4e6f-a072-c1dd32d4d182" />

<p>
<b>
Das Passwort <i>masterkey<i> für den sysdba darf niemals genutzt werden, es ist das Standardkennwort und jeder der den Server der Datenbank erraten kann, hat damit dann vollen Zugriff. 
</b>

Für Verwirrung sorgt gerne der Pfad zu der Datenbank. Er bezieht sich auf den DB-Server und wo dort die DB liegt. Es sollten also die entsprechenden Verzeichnisse auch existieren.<br>
Alternativ gibt man hier keinen Pfad an, sondern nur den Namen der Datenbank. Dann wird die Datei, entsprechend der Konfiguration des Datenbankservers, abgelegt.
Ist der Server <i>localhost</i>, dann prüft das Setup den Pfad und legt ihn notfalls an.
</p>
<p>
Mit dem Button "Erstellen" wird dann die DB erzeugt, initialisiert und das Admin-Kennwort eingetragen.
</p>

[Zurück](https://github.com/Target42/MitbestimmIT/wiki/Setup-Administrator)
[Weiter](https://github.com/Target42/MitbestimmIT/wiki/Setup-Zertifkate)