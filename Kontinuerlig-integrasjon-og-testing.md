## Kontinuerlig integrasjon (CI)
I CI-prosessen kjøres tester automatisk ved endringer som pushes til `main` eller `development`. Dette skal sikre at endringer som blir pushet til utviklingsgrenen og hovedgrenen ikke ødelegger den allerede fungerende koden.
### Node.js CI
Pipeline som kjører frontend koden med Node.js, stegene som blant annet kjøres er 'install', 'build' og 'test':

<img src="https://github.com/user-attachments/assets/77396969-739a-438b-bc39-c1b0f6bf24fd" alt="CI frontend" height="280"/>
<img src="https://github.com/user-attachments/assets/65b2177b-15d9-47a2-9a53-af334db5d18f" alt="CI frontend steg" height="280"/>

### .NET CI
Pipeline som sjekker at .Net prosjekt builder. Brukes for backend.

<img width="790" alt=".Net CI" src="https://github.com/user-attachments/assets/a7d7f452-ce45-4003-9626-182725f017d9" />


## Testing

### Frontend enhetstester med Vitest
For testing av frontend koden ble det brukt enhetstester med Vitest. Vitest kjører testene raskt og støtter TypeScript.

Testene kjøres med `npm test` og for å kjøre testene med testdekningen kjører man `npm coverage`. Under vises testdekningen på frontend:

<img src="https://github.com/user-attachments/assets/e1dcd426-a740-4d67-858e-7e4c7f06dfc8" alt="Testdekning frontend" height="350"/>
<img src="https://github.com/user-attachments/assets/64ee5f35-2962-42f9-8cff-7c6779bd4240" alt="Testdekning frontend 2" height="350"/>



### Backend enhetstester med xUnit
For testing av backend ble det brukt xUnit for å lage enhetstester. xUnit støtter .Net og har åpen kildekode.
Enhetstestene for backend kan kjøres ved å først navigere inn i backend.Tests, deretter kjøre `dotnet test` .

<img width="720" alt="Testdekning backend" src="https://github.com/user-attachments/assets/14e70e8e-bc46-4c07-8ac5-c7fa81ce45cf" />

