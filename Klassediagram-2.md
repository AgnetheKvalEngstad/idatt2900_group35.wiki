# Klassediagram
Systemet består av flere klasser som er koblet sammen gjennom relasjoner. User har 'en til mange' relasjon med Topic, siden en bruker kan ha flere temaer. Topic har 'en til en' relasjoner med Reason, Subtopic og Task, som tilsvarerer 'Hvorfor', 'Hvordan' og 'Oppgave' seksjonene på siden. Task har 'en til mange' forhold med Question, siden en oppgave kan ha flere sprsmål. Bonus er en selvstendig klasse som representerer belønninger i systemet. Relasjonene er implementert med fremmednøkler og konfigureres i BackendDbContext.

![Klassediagram](https://github.com/user-attachments/assets/63027468-2bcd-4149-9701-706f111f4c74)

