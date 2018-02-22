![](https://drive.google.com/open?id=15CKQPfro2QahTiIC0VB1sW0F8M2Q-kCy)
# Esdeveniments
**Esdeveniments (id_esdevenimen, nom, data_inici, data_fi, lloc, descripcio)**
* PK: id_esdevenimen
* AK: descripcio

# Participants
**Participants (id_esdevenimen, id_persones, tipus)**
* PK: id_esdevenimen, id_persones
* FK: id_esdevenimen --> id_esdevenimen(Esdeveniments)
* FK: id_persones --> id_persones(Persones)
* FK: tipus --> tipus(Estatus)

# Estatus
**Estatus (tipus,color)**
* PK: tipus
* AK: color

# Persones
**Persones (id_persona, nom, data_de_neix, id_grup, curs, pertany, drets_d'imatge)**
* PK: id_persona
* FK: id_grup --> id_grup(Grups)
* FK: curs --> curs(Cursos)

# Llistin
**Llistin (id_persona, telefon)**
* PK: id_persona, telefon
* FK: id_persona --> id_persona(Persones)
* FK: telefon --> telefon(Telefons)

# Telefons
**Telefons (telefon)**
* PK: telefon

# Mail_llistin
**Mail_llistin (id_persona, mail)**
* PK: id_persona, mail
* FK: id_persona --> id_persona(Persones)
* FK: mail --> mail(Mails)

# Mails
**Mails (mail)**
* PK: mail

# Grups
**Grups (id_grup, nom, curs_inici, curs_final)**
* PK: id_grup
* FK: curs_inici --> curs(Cursos)
* FK: curs_final --> curs(Cursos)

# Cursos
**Cur (curs)**
* PK: curs

# Monitors
**Monitors (id_monitors, nom, data_neixement, titulacio, id_grup)**
* PK: id_monitors
* FK: id_grup --> id_grup(Grups)
