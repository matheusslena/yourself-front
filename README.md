# Yourself

![React Native](https://img.shields.io/badge/React_Native-20232A?logo=react&logoColor=61DAFB) ![Expo](https://img.shields.io/badge/Expo-000020?logo=expo&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black) ![NativeWind](https://img.shields.io/badge/NativeWind-06B6D4?logo=tailwindcss&logoColor=white)

App mobile para organizar tarefas e estudos com o método pomodoro, com gamificação: cada atividade concluída rende pontos para trocar por itens na loja do app.

Projeto de conclusão do curso Técnico em Desenvolvimento de Sistemas (SENAI, 2024), feito em equipe de quatro pessoas. Este é o front-end; a API está em [yourself-back](https://github.com/matheusslena/yourself-back).

> Este repositório é uma cópia do projeto original da equipe, que reenviei aqui depois de perder o acesso ao computador onde estava o repositório local.

## Funcionalidades

- Cadastro e login com Firebase Authentication.
- Timer pomodoro com tempos de foco e pausa configuráveis.
- Registro de atividades e estatísticas do usuário.
- Loja de itens comprados com os pontos das atividades.
- Perfil, preferências e tutorial de primeiro acesso.

## Tecnologias

- React Native com Expo e Expo Router (navegação por arquivos em `src/app`).
- TypeScript.
- NativeWind (Tailwind) e React Native Paper para a interface.
- Firebase no cliente; o restante dos dados passa pela API em Node.js.

## Estrutura

```
src/app/          telas (login, cadastro, abas: home, atividades, pomodoro, loja, perfil, ajustes)
src/components/   componentes reutilizáveis
src/services/     chamadas à API
src/constants/    rotas da API e constantes
```

## Como rodar

```bash
git clone https://github.com/matheusslena/yourself-front.git
cd yourself-front
npm install
```

Crie um arquivo `.env` com as chaves de um projeto Firebase seu:

```
EXPO_PUBLIC_FIREBASE_API_KEY=
EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN=
EXPO_PUBLIC_FIREBASE_PROJECT_ID=
EXPO_PUBLIC_FIREBASE_STORAGE_BUCKET=
EXPO_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=
EXPO_PUBLIC_FIREBASE_APP_ID=
```

Depois inicie com `npm start` e abra no Expo Go, no emulador Android ou no navegador (`npm run web`). O endereço da API fica em `src/constants/Routes.ts`.
