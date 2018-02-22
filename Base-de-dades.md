# Esdeveniments
**Esdeveniments (Id_esdeveniments, Nom, Data_Inici, Data_Fi, LLoc, Descripcio)**
* PK:Id_esdeveniments
* AK:Descripcio

# Participants
**Participants (Id_esdeveniments, Id_persona, Id_estatus)**
* PK:Id_esdeveniments,Id_persona
* FK:Id_esdeveniments --> Id_esdeveniments (**Esdeveniments**)
* FK:Id_persona --> Id_persona (**Persones**)
