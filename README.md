# NeuroAction Frontend

Interface web em Next.js para visualizar uma simulação neural 3D com neurônios, sinapses e painel de controle.

## Tecnologias
- Next.js
- React
- TypeScript
- Three.js

## Pré-requisitos
- Node.js instalado
- Backend em execução (padrão: `http://localhost:8080`; sobrescreva com a variável `NEXT_PUBLIC_API_URL`, ver `.env.example`)

## Instalação
```bash
npm install
```

## Desenvolvimento
```bash
npm run dev
```

## Build
```bash
npm run build
```

## Observações
- A tela principal fica em `src/pages/index.tsx`.
- A cena 3D e os controles ficam em `src/components/BrainScene.tsx`.
- O HUD está em `src/components/HUD.tsx`.
- O frontend consome os endpoints:
  - `GET {NEXT_PUBLIC_API_URL}/brain/state`
  - `GET/POST {NEXT_PUBLIC_API_URL}/brain/thought`

## Autoria
Pedro Lucas Ramos de Oliveira Marques

## Licença
Apache-2.0

