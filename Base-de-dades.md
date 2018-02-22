# Esdeveniments
**Esdeveniments (Id_esdeveniments, Nom, Data_Inici, Data_Fi, LLoc, Descripcio)**
* PK:Id_esdeveniments
* AK:Descripcio

# Participants
**Participants (Id_esdeveniments, Id_persona, Tipus)**
* PK:Id_esdeveniments, Id_persona

# Estatus
**Estatus (Tipus, Color)**
* PK:Tipus

# Persones
**Persones (Id_persones, Nom, Data_de_neix, Id_grup, Curs, Pertany, Drets d'imatge)**
* PK:Id_persones

# Llistin
**Llistin (Id_persones, Telefon)**
* PK:Id_persones, Telefon

# Telefons
**Telefons (Telefon)**
*PK:Telefon

