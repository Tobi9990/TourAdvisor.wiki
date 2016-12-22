# Konzeptionelles Modell
![Konzeptionelles Modell](https://www.dropbox.com/home/htlvillach/5ahifs/BSD(REL%2CEDK)/Datenmodelle?preview=Konzeptionelles_Modell_%C3%BCberarbeitet.jpg)

# Logisches Modell

Primary Key: **Text**

Foreign Key: _Text_


Person(**PId**, Name)

Administrator(**PId**, Name, Adminrechte, _StadtId1_)

FK: foreign key (StadtId1) references (StadtId)

User(**PId**, Name, Userrechte, _StadtId1_)

FK: foreign key (StadtId1) references (StadtId)

Stadtplan(**StadtId**, Bezeichnung)

Strassenabschhnitt(**AId**, Objekt, _StadtId1_)

FK: foreign key (StadtId1) references (StadtId)

Sehenswürdigkeit(**SId**, Name, Koordinaten, Beschreibung, _AId1_)

FK: foreign key (AId1) references (AId)

Sehenswürdigkeit_angesehen (_**PId**_, _**SId**_)