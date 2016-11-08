create table Person(
Pid number(4) primary key,
pname varchar(30)
);

create table Stadtplan(
Stid number(4) primary key, 
bez varchar(30)
);

create table stadtplanadmin(
 Pid number(4) primary key,
 pname varchar(30),
 adminrechte varchar(30),
 
 foreign key (pid) references Person(Pid),
 foreign key (Stid) references Stadtplan(Stid)
);

create table User(
Pid number(4) primary key, 
uname varchar(30),
userrechte varchar(30),

 foreign key (pid) references Person(Pid),
 foreign key (Stid) references Stadtplan(Stid)
);

create table strassenabschnitt(
aid number(4) primary key,
objekt SDO_GEOMETRY,
  foreign key (Stid) references Stadtplan(Stid)
);
  
create table sehenswurdigkeit(
swid number(4) primary key,
swname varchar(30),
beschreibung varchar(30),

foreign key (aid) references strassenabschnitt(aid)
);

create table sehenswurdigkeit_angesehen(
pid number(4),
swid number(4),
unique (pid, swid),

foreign key (pid) references Person(pid),
foreign key (swid) references sehenswurdigkeit(swid)
);
