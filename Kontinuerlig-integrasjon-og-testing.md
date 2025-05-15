## Kontinuerlig integrasjon (CI)
I CI-prosessen kjøres tester automatisk ved endringer som pushes til `main` eller `development`. Dette skal sikre at endringer som blir pushet til utviklingsgrenen og hovedgrenen ikke ødelegger den allerede fungerende koden.
### Node.js CI
Pipeline som kjører frontend koden med Node.js, stegene som blant annet kjøres er 'install', 'build' og 'test':

<img src="https://github.com/user-attachments/assets/77396969-739a-438b-bc39-c1b0f6bf24fd" alt="Testdekning frontend" height="280"/>
<img src="https://github.com/user-attachments/assets/65b2177b-15d9-47a2-9a53-af334db5d18f" alt="Testdekning frontend" height="280"/>




## Testing

### Frontend enhetstester med Vitest
For testing av frontend koden ble det brukt enhetstester med Vitest. Vitest kjører testene raskt og støtter TypeScript.

Testene kjøres med `npm test` og for å se testdekningen kjører man `npm coverage`. Under vises testdekningen på frontend:

<img src="https://github.com/user-attachments/assets/14d77fcf-bd35-418c-99a8-cec581268ec3" alt="Testdekning frontend" height="350"/>
<img src="https://github.com/user-attachments/assets/92f8fbbe-4244-4d45-a3c9-9e6b9e2e99ca" alt="Testdekning frontend 2" height="350"/>

### Backend enhetstester med ...
