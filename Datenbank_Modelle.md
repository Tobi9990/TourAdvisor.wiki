# Konzeptionelles Modell
![Konzeptionelles Modell](https://github.com/Tobi9990/TourAdvisor/blob/master/Datenmodelle/Konzeptionelles_Modell.PNG)

# Logisches Modell

Person(**PId**, Name)

Administrator(**PId**, Name, Adminrechte)

User(**PId**, Name, Userrechte, _StadtId_)

FK: fk1(PId) ref (StadtId)

Stadtplan(**StadtId**, Bezeichnung)

Strassenabschhnitt(**AId**, Objekt, _StadtId_)

FK: fk2(AId) ref (StadtId)

Sehenswürdigkeit(**SId**, Name, Koordinaten, Beschreibung, _AId_)

FK: fk3(SId) ref (AId)