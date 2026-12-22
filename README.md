# Sistema de RH — Vitrine de Portfólio

Sistema de gestão de pessoas para as áreas de **Departamento Pessoal (DP)**, **Recursos Humanos (RH)** e **Administrativo (ADM)**: controle de ponto, contracheques, documentos e treinamento em um só lugar.

> Vitrine de portfólio: este repositório apresenta o projeto e uma prévia demonstrativa com dados fictícios. O código-fonte completo do sistema não é publicado aqui.

## Prévia demonstrativa

Abra o `index.html` deste repositório ou a versão publicada no GitHub Pages:

- https://luckassouzahd.github.io/sistema-rh-portfolio/

A prévia simula, no navegador, os módulos de ponto, contracheque, documentos e treinamento, sem enviar dados a nenhum servidor.

## Módulos

- **DP / RH / ADM** — cadastro de colaboradores, cargos, departamentos e permissões por perfil.
- **Ponto** — registro de entrada, saída e intervalos, espelho de ponto e justificativas.
- **Contracheque** — consulta e download do contracheque mensal pelo colaborador.
- **Documentos** — envio, organização e consulta de documentos do colaborador.
- **Treinamento** — trilhas, cursos e registro de conclusão.

## Stack

- **TypeScript**
- **React** (hooks)
- **TanStack React Query** para dados do servidor
- Actions tipadas cliente-servidor e schema no servidor

## Estrutura do projeto (sistema completo)

```text
src/
  components/   componentes de interface reutilizáveis
  pages/        telas: dashboard, ponto, contracheque, documentos, treinamento
  hooks/        hooks de dados e de sessão
  lib/          utilitários e cliente de actions tipadas
server/
  actions/      actions tipadas cliente-servidor
  schema/       schema e validações do servidor
```

## Comandos de instalação e execução (sistema completo)

Pré-requisitos: Node.js 18+ e npm.

```bash
# instalar dependências
npm install

# ambiente de desenvolvimento
npm run dev

# checagem de tipos
npm run typecheck

# build de produção
npm run build

# pré-visualizar o build
npm run preview
```

## Autor

Lucas da Silva Souza — desenvolvedor fullstack.
Perfil: https://github.com/LuckasSouzahd
