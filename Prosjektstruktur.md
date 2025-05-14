## Frontend rammeverk
- **React** - UI bibliotek
- **Vite** - Byggeverktøy
- **TypeScript** - Typet JavaScript
- **React Router** - Navigasjon for React
- **Vitest** - Testsystem
- **Jest** - Test rammeverk
- **Tailwind CSS** - CSS rammeverk
- **MUI (Material UI)** - Komponentbibliotek
## Backend rammeverk

## Frontend biblioteker
- `@mui/icons-material` - Material Design ikoner for MUI.
- `@emotion/react` - Bibliotek for å skrive CSS direkte i TypeScript med React støtte.
- `@emotion/styled` - Støtter å lage React komponenter med 'styled' variabel.
- `@tailwindcss/vite` - Integrering av Tailwind CSS med Vite.
- `@react-router/fs-routes` - Automatisk routing basert på filstruktur.
- `axios` - For HTTP-forespørsler til API-er.
- `react-cookie` - Bibliotek for håndtering av informasjonskapsler i React.
- `react-confetti` - React-komponent som viser konfetti animasjon.
- `react-dom` - Knyter React komponenter til DOM-en i nettleseren.
- `react-router` - Håndterer routing og navigasjon.
- `react-use` - Samling av ferdigdefinerte React-hooks.
- `@testing-library/user-event` - Simulerer brukerinteraksjoner i tester.
- `react-test-renderer` - Renderer React komponenter i tester.
- `glob` - Finner filer basert på wildcards.
- `inflight` - Hindrer at samme asynkrone funksjon kjøres flere ganger samtidig.

## Backend biblioteker

## Frontend mappestruktur
- **`frontend/`** - Rotmappen for frontend.
  - **`src`/** - Inneholder kildekode og ressurser.
    - **`api/`** - Mappe for api-filer.
      - `axios.ts` - Fil for axios instans.
      - `bonusAPI.ts` - API-fil som håndterer henting av Bonus fra backend.
      - `reasonAPI.ts` - API-fil som håndterer henting av Reason fra backend.
      - `subtopicAPI.ts` - API-fil som håndterer henting av Subtopic fra backend.
      - `taskAPI.ts` - API-fil som håndterer henting av Task fra backend.
      - `topicAPI.ts` - API-fil som håndterer henting av Topic fra backend.
      - `userAPI.ts` - API-fil som håndterer henting av User fra backend.
    - **`components/`** - Mappe for komponenter.
        - **`dialogs/`** - Mappe for dialogkomponenter.
          - `DeleteDialog.tsx` - Komponent for 'Slett mine data'-dialog.
          - `HelpDialog.tsx` – Komponent for 'Hjelp'-dialog
          - `TextSizeDialog.tsx` - Komponent for 'Større skrift'-dialog
        - **`variants/`** - Mappe for variantkomponentene.
          - `CompletedVariant.tsx` – Komponent for fullført kurs.
          - `InputVariant.tsx` – Komponent for innskrivningsoppgaver.
          - `MultipleChoiceVariant.tsx` – Komponent for flervalgsoppgaver.
          - `TextVariant.tsx` – Komponent for temainformasjon.
          - `TrueFalseVariant.tsx`- Komponent for sant/usant oppgaver.
      - `BonusCard.tsx` - Komponent for bonuskort på profilside.
      - `ButtonGroup.tsx` - Komponent for navigasjonsknapper på temaside.
      - `Footer.tsx` - Komponent for applikasjonens footer.
      - `Header.tsx` - Komponent for applikasjonens header.
      - `ProgressBar.tsx` - Komponent for progresjonsbarene på hjemmeside og temaside.
      - `TopicCard.tsx` - Komponent for temakort på hjemmeside.
      - `TopicMenu.tsx` - Komponent på meny på temaside.
      - `TopicPageCard.tsx` - Komponent for kort på temaside.
    - **`hooks/`** - Mappe for egendefinerte React hooks
      - `useBonuses.ts` - React hook for bonus innhold.
      - `useReason.ts` - React hook for reason innhold.
      - `useSubtopic.ts` - React hook for undertema innhold.
      - `useTask.ts` - React hook for oppgave innhold. 
      - `useTopics.ts` - React hook tema innhold.
      - `useUser.ts` - React hook for bruker innhold.
    - **`pages/`** - Mappe for sider i applikasjonen.
      - `Homepage.tsx` - Komponent for applikasjonens hjemmeside.
      - `OnboardingPage.tsx` - Komponent for applikasjonens start side.
      - `ProfilePage.tsx` - Komponent for applikasjonens profilside.
      - `TopicPage.tsx` - Komponent for applikasjonens temaside.
    - **`theme/`** - Mappe for temafil.
      - `theme.ts` - Temafil for MUI komponenter.
    - **`utils/`** - Mappe for utils.
      - `utils.ts` - Utils-fil med hjelpefunksjoner.
    - **`__tests__/`** - Mappe for enhetstestene.
      - **`components/`** - Mappe for tester av komponentene i applikasjonen.
        - **`dialogs/`** - Mappe for tester av dialogkomponentene.
          - `HelpDialog.test.tsx` – Testfil for HelpDialog.
          - `TextSizeDialog.test.tsx` - Testfil for TextSizeDialog.
        - **`variants/`** - Mappe for tester av variantkomponentene.
          - `CompletedVariant.test.tsx` – Testfil for CompletedVariant.
          - `InputVariant.test.tsx` – Testfil for InputVariant.
          - `MultipleChoiceVariant.test.tsx` – Testfil for MultipleChoiceVariant.
          - `TextVariant.test.tsx` – Testfil for TextVariant.
          - `TrueFalseVariant.test.tsx`- Testfil for TrueFalseVariant.
        - `BonusCard.test.tsx` - Testfil for BonusCard.
        - `ButtonGroup.test.tsx` - Testfil for ButtonGroup.
        - `Footer.test.tsx` - Testfil for Footer.
        - `Header.test.tsx` - Testfil for Header.
        - `ProgressBar.test.tsx` - Testfil for ProgressBar.
        - `TopicCard.test.tsx` - Testfil for TopicCard.
        - `TopicMenu.test.tsx` - Testfil for TopicMenu.
        - `TopicPageCard.test.tsx` - Testfil for TopicPageCard.
      - **`pages/`** - Mappe for tester av sidene i applikasjonen.
        - `Homepage.test.tsx` - Testfil for hjemmesiden.
        - `Onboarding.test.tsx` - Testfil for onboarding siden.
        - `ProfilePage.test.tsx` - Testfil for profilsiden.
        - `TopicPage.test.tsx` - Testfil for temasiden.
    - `App.tsx` - Hovedkomponenten for React-applikasjonen.
    - `index.css` - Styling fil for applikasjonen.
    - `main.tsx` - Hovedfil for kjøring av av applikasjonen.
    - `vite-env.d.ts` - TypeScript deklarasjonsfil for Vite.
  - `.env` - Miljøvariabler som brukes i prosjektet.
  - `.gitignore` - Filer og mapper som skal ignoreres av Git.
  - `Readme.md` - Dokumentasjon om prosjektet.
  - `eslint.config.js` - Konfigurasjonsfil for kodekvalitet med ESLint.
  - `index.html` - Hoved HTML-fil for applikasjonen.
  - `package-lock.json` - Låser avhengigheter for sikker installasjon.
  - `package.json` - Inneholder script, avhengigheter og annen metadata.
  - `tsconfig.app.json` - TypeScript-konfigurasjonsfil for applikasjonen.
  - `tsconfig.json` - Hovedkonfigurasjonsfil for TypeScript.
  - `tsconfig.node.json` - TypeScript-konfigurasjonsfil for Node-miljøet.
  - `vite.config.ts` - Vite konfigurasjonsfil.



## Backend mappestruktur