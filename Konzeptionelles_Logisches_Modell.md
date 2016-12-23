# Konzeptionelles Modell
![Konzeptionelles Modell](https://kslcya.bn1304.livefilestore.com/y3mBpKhduvpiSz0qPx3SiANj-KHewk_YSO3WlHLI_vb3HGcfJntdnl4l-NKoiniMKWxda73U53IAJwLJOeVsPYBiLN7WMI0ZQIBsvrMUOlTC60cYUHoJDS2TQ2_MIFHMMMIrO-Mv5-y-I8ApYsg8Zp9s1CWVH1FK64q1Ux6_ptwTW4?)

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