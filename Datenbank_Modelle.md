# Konzeptionelles Modell
![Konzeptionelles Modell](https://github.com/Tobi9990/TourAdvisor/blob/master/Datenmodelle/Konzeptionelles_Modell.PNG)

# Logisches Modell

Person(**PId**, Name)

Administrator(**PId**, Name, Adminrechte)

User(**PId**, Name, Userrechte, _StadtId_)

Stadtplan(**StadtId**, Bezeichnung)

Strassenabschhnitt(**AId**, Objekt, _StadtId_)

Sehenswürdigkeit(**SId**, Name, Koordinaten, Beschreibung, _AId_)