<div align="center">

# ◈ Yekun Dream

**Seu progresso de leitura e de streaming em um só lugar: um site, uma extensão e uma única conta.**

Acompanhe mangás, manhwas, animes, webtoons, séries e livros em qualquer site, sem perder o capítulo onde parou.

[![Acessar o site](https://img.shields.io/badge/🌐_Acessar_o_site-yekundream.com.br-00A8CC?style=for-the-badge)](https://yekundream.com.br/)
[![Instalar extensão](https://img.shields.io/badge/🧩_Instalar_na-Chrome_Web_Store-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/yekun-dream/cnoihdnddebmccpmaognclbmilabmodf)

![Next.js](https://img.shields.io/badge/Next.js_15-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Chrome Extension](https://img.shields.io/badge/Chrome_Extension-Manifest_V3-4285F4?logo=googlechrome&logoColor=white)
![Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?logo=googlegemini&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

</div>

> 🔒 **Sobre este repositório:** é apenas uma **vitrine** do projeto. O código-fonte do site e da extensão é **privado e proprietário** (todos os direitos reservados). Aqui você encontra a visão geral do produto, a arquitetura em alto nível e as decisões de arquitetura e produto por trás dele. É um **projeto pessoal, desenvolvido com apoio de IA**.

---

## 📌 O problema

Quem lê e assiste em vários sites ao mesmo tempo (scans, leitores online e plataformas de streaming) acaba com o progresso espalhado: abas esquecidas, favoritos desorganizados e a mesma obra duplicada em cada lugar.

O **Yekun Dream** resolve isso com **uma entrada por obra**, que reúne todas as fontes onde você já leu ou assistiu, com histórico, lembretes de lançamento e sincronização entre navegadores.

---

## 🧩 Um ecossistema com duas peças

| | 🌐 Site | 🧩 Extensão para Chrome |
|---|---|---|
| **Papel** | Catálogo, biblioteca na nuvem e comunidade | Rastreamento automático enquanto você navega |
| **Onde roda** | [yekundream.com.br](https://yekundream.com.br/) | Qualquer página, direto no navegador |
| **O que faz** | Wiki e catálogo canônico de obras, "Continuar lendo", perfil público, comunidades, notificações | Detecta título e capítulo, salva o progresso com 1 clique, avisa de lançamentos |
| **Stack** | Next.js 15, React 19, TypeScript, Tailwind | JavaScript, Manifest V3, Shadow DOM |

### Como as duas peças trabalham juntas

```mermaid
flowchart LR
    subgraph Navegador
        EXT["🧩 Extensão<br/>detecta e salva o progresso"]
        WEB["🌐 Site<br/>biblioteca, catálogo, comunidade"]
    end

    DB[("☁️ Banco de dados em nuvem<br/>(Supabase / PostgreSQL)")]
    AI["🤖 IA (Gemini)<br/>curadoria do catálogo"]

    EXT <-->|"sincronização"| DB
    WEB <-->|"leitura e escrita"| DB
    EXT -. "reconhece a obra pelo catálogo" .-> DB
    DB --> AI
    AI -->|"obra canônica + sinopse"| DB
    EXT <-. "login unificado" .-> WEB
```

1. **Você navega normalmente.** A extensão reconhece a obra e o capítulo ou episódio da página, mesmo em sites muito diferentes entre si.
2. **Salva em 1 clique** (ou automaticamente em vídeos). O progresso fica guardado localmente e é sincronizado com a nuvem.
3. **O site mostra tudo isso em qualquer dispositivo.** A biblioteca aparece pronta, com a opção de continuar de onde parou.
4. **Uma conta só.** Quem entra no site é reconhecido pela extensão, sem precisar configurar nada de novo.
5. **O catálogo melhora com o uso.** Obras novas passam por uma fila de curadoria com IA e viram entradas canônicas, com sinopse limpa em português.

---

## ✨ Principais recursos

### 🧩 Extensão
- **Uma obra, várias fontes:** o mesmo título agrupa todos os sites onde você leu ou assistiu, com o capítulo de cada um e um histórico recente.
- **Rastreamento automático de vídeo:** salva o episódio quando você assiste à maior parte dele, com proteção contra avanços falsos por pulos na barra de progresso.
- **Reconhecimento de títulos:** consulta fontes públicas (AniList e MangaDex) e um catálogo colaborativo de apelidos para identificar a mesma obra com nomes diferentes.
- **Botão flutuante isolado** (Shadow DOM), que não interfere nos estilos da página nem sofre interferência deles.
- **Alertas de lançamento** em horários definidos, respeitando obras em hiato, canceladas ou concluídas.
- **Controle de privacidade:** lista de sites permitidos e bloqueados, sem anúncios e sem telemetria de terceiros.
- **Local-first:** funciona offline, tem backup em arquivo e espelhamento opcional em uma pasta do seu computador.
- **Múltiplos temas** visuais e ícone que acompanha o tema.

### 🌐 Site
- **Catálogo e wiki** de mangás, manhwas, manhuas, animes, livros, filmes e séries, com sinopses que se adaptam ao idioma do navegador.
- **Biblioteca na nuvem** com "Continuar lendo" e avanço de capítulo direto do navegador.
- **Comunidades** com hierarquia de cargos, convites, ranking e duelos.
- **Perfil público** de leitor, com obras favoritas e níveis de leitura.
- **Central de notificações** em tempo real.
- **Painel administrativo** para curadoria do catálogo, com apoio de IA.
- **Login com Google (OAuth 2.0 + PKCE)** e também com senha forte.

---

## 🏗️ Decisões de arquitetura e produto

- **Sincronização sem conflito:** estratégia *last-write-wins* com exclusão lógica (*tombstones*), que mantém site e extensão consistentes mesmo com edições simultâneas em vários dispositivos.
- **Contrato de compatibilidade entre as duas peças:** como atualizar a extensão passa por revisão da loja, o site só evolui de forma aditiva e retrocompatível com a versão publicada.
- **Segurança em camadas:** regras de acesso por linha no banco, validação de senha no próprio banco, proteção contra redirecionamento aberto no login e validação de origem nas mensagens entre páginas.
- **Privacidade por padrão:** links podem ser criptografados no dispositivo do usuário (criptografia ponta a ponta), de modo que o servidor nunca vê o conteúdo.
- **Curadoria assistida por IA** com saída estruturada, para transformar submissões brutas em entradas de catálogo consistentes.
- **Qualidade:** suítes de testes automatizados nas duas frentes (unitários, segurança e ponta a ponta) e implantação em contêineres.
- **Documentação viva:** planos e especificações escritos antes da implementação de cada funcionalidade.

---

## 📸 Telas

> Adicione aqui imagens ou GIFs da interface.

| Página inicial do site | Popup da extensão |
|---|---|
| `[INSERIR GIF/PRINT AQUI]` | `[INSERIR GIF/PRINT AQUI]` |

| Botão flutuante em um leitor | Biblioteca / "Continuar lendo" |
|---|---|
| `[INSERIR GIF/PRINT AQUI]` | `[INSERIR GIF/PRINT AQUI]` |

| Catálogo e página de obra | Comunidades e perfil |
|---|---|
| `[INSERIR GIF/PRINT AQUI]` | `[INSERIR GIF/PRINT AQUI]` |

---

## 🚀 Experimente

1. 🧩 **[Instale a extensão na Chrome Web Store](https://chromewebstore.google.com/detail/yekun-dream/cnoihdnddebmccpmaognclbmilabmodf)**
2. 🌐 **[Crie sua conta em yekundream.com.br](https://yekundream.com.br/)**
3. 📖 Leia ou assista normalmente: o resto é automático.

---

## 🌎 In English (for recruiters)

**Yekun Dream** is a personal project I conceived, directed and shipped to production: a Next.js web platform and a Chrome extension (Manifest V3) sharing a Supabase backend. I built it combining **AI-assisted development** (Claude, Codex, Gemini and others) with hand-written code, which let me go from idea to a published product while learning modern web architecture. My day job is **technical support for telephony (Asterisk/PABX, VoIP)**, and this is where I practice automation and software development on my own.

Highlights: unified authentication (Google OAuth 2.0 + PKCE), conflict-free sync (last-write-wins with tombstones), optional client-side end-to-end encryption, an AI-assisted catalog curation pipeline (Google Gemini with structured outputs), a backward-compatibility contract between a store-reviewed extension and a continuously deployed web app, automated test suites and containerized deployment.

> The source code is private. Happy to walk through the architecture and the product decisions in a conversation.

---

## 👤 Autor

Projeto pessoal desenvolvido com apoio de IA (Claude, Codex, Gemini e outras), combinado com código escrito à mão. Atuo profissionalmente como **Analista de Suporte em telefonia (Asterisk/PABX)**.

Criado por **Sentsuy** (*Sentsuy Corp*).

- 🌐 [yekundream.com.br](https://yekundream.com.br/)
- 💼 [LinkedIn: linkedin.com/in/sentsuy](https://www.linkedin.com/in/sentsuy/)

---

<sub>© Sentsuy Corp. Todos os direitos reservados. O código-fonte é proprietário e não está disponível publicamente. Este repositório contém apenas material de divulgação.</sub>
