## Frontend rammeverk

## Backend rammeverk

## Frontend biblioteker

## Backend biblioteker

## Frontend mappestruktur
- **`frontend/`** - Rotmappen for frontend.
  - **`src`/** - Inneholder kildekode og ressurser.
    - `App.tsx` - Hovedkomponenten for React-applikasjonen.
    - `index.css` - Styling fil for applikasjonen.
    - `main.tsx` - Hovedfil for kjøring av av applikasjonen.
    - **`components/`**
      - `ButtonGroup.tsx`
      - `Footer.tsx`
      - `Header.tsx`
      - `ProgressBar.tsx`
      - `TopicCard.tsx`
      - `TopicMenu.tsx`
      - `TopicPageCard.tsx`
    - **`hooks/`**
      - `useReason.ts`
      - `useSubtopic.ts`
      - `useTask.ts`
      - `useTopics.ts`
      - `useUser.ts`
    - **`pages/`**
      - `Homepage.tsx`
      - `OnboardingPage.tsx`
      - `ProfilePage.tsx`
      - `TopicPage.tsx`
    - **`theme/`**
      - `theme.ts`
    - **`utils/`**
      - `utils.ts`
    - **`api/`**
      - `reasonAPI.ts`
      - `subtopicAPI.ts`
      - `taskAPI.ts`
    - **`__tests__/`** - Mappe for enhetstestene.
      - **`components/`** - Mappe for tester av komponentene i applikasjonen.
        - **`dialogs/`** - Mappe for tester av dialogkomponentene.
          - `HelpDialog.test.tsx` – Test for HelpDialog.
          - `TextSizeDialog.test.tsx` - Test for TextSizeDialog.
        - **`variants/`** - Mappe for tester av variantkomponentene.
          - `CompletedVariant.test.tsx` – 
          - `InputVariant.test.tsx` – 
          - `MultipleChoiceVariant.test.tsx` – 
          - `TextVariant.test.tsx` – 
          - `TrueFalseVariant.test.tsx`
        - `ButtonGroup.test.tsx`
        - `Footer.test.tsx`
        - `Header.test.tsx`
        - `ProgressBar.test.tsx`
        - `TopicCard.test.tsx`
        - `TopicMenu.test.tsx`
        - `TopicPageCard.test.tsx`
      - **`pages/`** - Mappe for tester av sidene i applikasjonen.
        - `Homepage.test.tsx` - Test for hjemmesiden.
        - `Onboarding.test.tsx` - Test for onboarding siden.
        - `ProfilePage.test.tsx` - Test for profilsiden.
        - `TopicPage.test.tsx` - Test for temasiden.
  - `.env` - Miljøvariabler som brukes i prosjektet.
  - `.gitignore` - Filer og mapper som skal ignoreres av Git.
  - `Readme.md` - Dokumentasjon om prosjektet.
  - `eslint.config.js` - Konfigurasjonsfil for kodekvalitet med ESLint.
  - `index.html` - Hoved HTML-fil for applikasjonen.
  - `package.json` - Inneholder script, avhengigheter og annen metadata.
  - `tsconfig.app.json` - TypeScript-konfigurasjonsfil for applikasjonen.
  - `tsconfig.json` - Hovedkonfigurasjonsfil for TypeScript.
  - `tsconfig.node.json` - TypeScript-konfigurasjonsfil for Node-miljøet.
  - `vite.config.ts` - Vite konfigurasjonsfil



## Backend mappestruktur