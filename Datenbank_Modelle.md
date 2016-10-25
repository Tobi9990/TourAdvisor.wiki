# Konzeptionelles Modell
![Konzeptionelles Modell](https://github.com/Tobi9990/TourAdvisor/blob/master/Datenmodelle/Konzeptionelles_Modell_überarbeitet1.jpg)

# Logisches Modell

Person(**PId**, Name)

Administrator(**PId**, Name, Adminrechte, _StadtId1_)

FK: foreign key (StadtId1) references (StadtId)

User(**PId**, Name, Userrechte, _StadtId1_)

FK: foreign key (StadtId1) references (StadtId)

Stadtplan(**StadtId**, Bezeichnung)

Strassenabschhnitt(**AId**, Objekt, _StadtId_)

FK: foreign key (StadtId1) references (StadtId)

Sehenswürdigkeit(**SId**, Name, Koordinaten, Beschreibung, _AId_)

FK: foreign key (AId1) references (AId)