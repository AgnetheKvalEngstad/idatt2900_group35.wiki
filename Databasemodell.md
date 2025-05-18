## Kort beskrivelse av databasen
Denne databasen er bygd opp slik at brukere/ Users er knyttet til temaer/ topics. Hver bruker kan ha flere tema. Temaer er knyttet til seksjonene 'Hvordan'/ Subtopic, 'Hvorfor'/ Reason og oppgave/Task. Oppgave/Task seksjonen er videre koblet til spørsmål/Questions. Relasjonene mellom entitetene er gjort gjennom primær og fremmednøkler.

## Databasemodell

### **User**
- `Id` (PK): Unik id for brukeren
- `Topics`: Samling av temaer knyttet til brukeren
- `TopicIds`: Samling av tema-id'er knyttet til brukeren
- `AllUserPoints` (Beregnet): Summen av oppnådde poeng fra alle oppgaver i brukerens temaer

### **Topic**
- `Id` (PK): Unik id for temaet.
- `Title`: Tittelen på temaet.
- `SkillLevel`: Ferdighetsnivå som kreves for temaet
- `Icon`: Ikon som representerer temaet
- `UserId` (FK): Referanse til brukeren som er koblet til temaet
- `Subtopic`: 'Hvordan' seksjonen knyttet til temaet
- `Task`: Oppgave knyttet til temaet
- `Reason`: Begrunnelse knyttet til temaet

### **Subtopic**
- `Id` (PK): Unik id for 'Hvordan' seksjonen
- `Title`: Tittelen på'Hvordan' seksjonen
- `SubtopicContent`: Innholdet i'Hvordan' seksjonen
- `IsRead`: Indikerer om 'Hvordan' seksjonen er lest
- `TopicId` (FK): Referanse til temaet det tilhører

### **Task**
- `Id` (PK): Unik id for oppgaven.
- `Title`: Tittelen på oppgaven
- `TaskContent`: Innholdet i oppgaven
- `IsDone`: Indikerer om oppgaven er fullført
- `TaskType`: Typen oppgave ("TrueFalse", "MultipleChoice", "Input")
- `Questions`: Samling av spørsmål knyttet til oppgaven
- `MaximumPoints` (Beregnet): Summen av poeng fra alle spørsmål i oppgaven
- `AchievedPoints`: Oppnådde poeng for oppgaven
- `TopicId` (FK): Referanse til temaet det tilhører

### **Reason**
- `Id` (PK): Unik id for 'Hvorfor' seksjonen
- `ReasonTitle`: Tittelen 'Hvorfor' seksjonen
- `ReasonContent`: Innholdet i 'Hvorfor' seksjonen
- `IsRead`: Indikerer om 'Hvorfor' seksjonen er lest.
- `TopicId` (FK): Referanse til temaet det tilhører

### **Question**
- `Id` (PK): Unik id for spørsmålet
- `QuestionText`: Spørsmålsteksten
- `CorrectAnswer`: Det korrekte svaret på spørsmålet (valgfritt)
- `Options`: Mulige alternativer for spørsmålet (valgfritt)
- `CorrectOption`: Det korrekte alternativet fra listen over alternativer (valgfritt)
- `Points` (Beregnet): Poeng  koblet til oppgaven blir tildelt basert på `TaskType` for den koblede oppgaven
- `TaskId` (FK): Referanse til oppgaven det tilhører