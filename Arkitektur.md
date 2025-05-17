# Arkitektur
## Desktop
I nettleseren har brukeren tilgang til applikasjonen. Webapplikasjonen er en side for eldre hvor de kan lære om nettsikkerhet på en engasjerende måte. Brukergrensesnittet som vises blir produsert i frontend.

## Frontend
Frontend arkitekturen er bygget med react, som er et komponent basert bibliotek som brukes til å utvikle brukergrensesnitt. Frontend har en modulær struktur hvor komponentene er sortert inn i gjenbrukbare enheter. Frontend bruker TypeScript for bedre type kontroll og lettere vedlikehold av koden. Material-UI (MUI) brukes til styling og innebygde komponenter, som sikrer et stilrent brukergrensesnitt og responsivt design. Kommuniksjonen med API-et håndteres med Axios.

## Backend
Backend arkitekturen tar i bruk kodespråket C# og følger en lagdelt struktur. Backend bruker Entity Framework som ORM-verktøy, med modeller som Task, Subtopic, Reason og Question. Backend eksponerer API'er som frontend bruker til å utføre CRUD-operasjoner, og håndterer logikk. Informasjonen som blir håndtert i backend blir lagret i PostgreSQL databasen.

## PosgreSQL Database
Informasjonen fra applikasjonen lagres i postgreSQL databasen

## Skisse av arkitekturen
<img width="208" alt="Arkitektur skisse" src="https://github.com/user-attachments/assets/a9ae8564-55e1-4eb7-a4ea-a42ea922f27b" />
