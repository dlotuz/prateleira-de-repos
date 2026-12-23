# Prateleira de Repositórios

Repositórios de IA de código aberto, separados pelo que você quer fazer. São 129 até agora. Cada um diz o que faz, o que precisa para rodar, quanto custa e qual produto conhecido ele substitui.

**Versão com filtros:** https://www.productweekly.com.br/prateleira

Um projeto do [Product Weekly](https://productweekly.com.br), o que importa em produto, toda semana. Curadoria de Eduardo Oliveira.

## Como ler cada item

- **Tipo:** App, Skill, Terminal e outros (explicados [no fim da página](#os-tipos)).
- **Nível:** Fácil (baixa e usa, ou abre no navegador), Médio (precisa do Claude Code ou do terminal) ou Avançado (servidor, GPU ou programação).
- **Precisa de:** o que você precisa ter para usar.
- **Alternativa a:** o produto pago ou fechado que ela substitui, quando existe.
- **Atenção:** licença, custo escondido, projeto parado ou qualquer coisa que você deve saber antes.
- **Testado pelo PW:** a gente instalou e usou de verdade. Os outros a gente ainda não testou.

## Antes de instalar, peça para a sua IA verificar

Nem tudo aqui foi testado por nós. Antes de instalar qualquer item, cole na sua IA (Claude Code, Codex…) o pedido abaixo, trocando o link:

```text
Antes de instalar, verifique este repositório: <link do repositório>. Leia o README e os arquivos de instalação e me diga: 1) o que ele instala no meu computador e onde; 2) se baixa ou roda algo da internet durante a instalação; 3) se pede chave de API, senha ou acesso a alguma conta; 4) se muda configurações do meu agente de IA ou do sistema; 5) a licença e se o projeto está ativo. Não instale nada até eu aprovar.
```

## Comece por aqui

- [Agent Browser](#agent-browser): Navegador feito para agentes de IA, da Vercel.
- [anarlog](#anarlog): Anotador de reuniões no estilo do Granola, que roda no computador.
- [Claude Code Safety Net](#claude-code-safety-net): Trava de segurança que roda antes de cada comando do agente e bloqueia o que é destrutivo, como apagar pastas, desfazer trabalho no Git ou ler arquivos de senha.
- [claude-video (/watch)](#claude-video-watch): Dá ao Claude a capacidade de assistir um vídeo.
- [DeepTutor](#deeptutor): Tutor de IA pessoal.
- [Diagram Design](#diagram-design): Skill que faz o agente desenhar diagramas com cara de revista.
- [Emil Kowalski Skills](#emil-kowalski-skills): 19 skills de design engineering do Emil Kowalski (ex-Vercel e Linear) para animação e acabamento de interface: escolhem a curva e a duração certas, revisam animações, coordenam o que se mexe junto e testam a tela com dados extremos.
- [FFmpeg Skill](#ffmpeg-skill): Dá ao agente de código um editor de vídeo local.
- [Firecrawl](#firecrawl): Lê sites inteiros e devolve o conteúdo limpo, em Markdown ou JSON, pronto para um agente usar.
- [Frontend Design](#frontend-design): Skill oficial da Anthropic que faz o agente agir como diretor de design.
- [GenOffice](#genoffice): Pacote de escritório aberto, alternativa ao Microsoft Office.
- [GSAP Skills](#gsap-skills): Skills oficiais do GSAP, a biblioteca de animação usada em sites como os da Apple: ensinam o agente a usar direito animação de entrada e saída, linha do tempo e efeito que acompanha a rolagem da página.
- [Handy](#handy): Ditado por voz que roda inteiro no computador.
- [Humanizer](#humanizer): Skill que reescreve texto gerado por IA para soar como uma pessoa escreveu, sem mudar o que ele diz.
- [Hyperframes](#hyperframes): Transforma HTML em vídeo.
- [Impeccable](#impeccable): Vocabulário de design para o agente.
- [last30days](#last30days): Skill que pesquisa o que as pessoas falaram de um tema nos últimos 30 dias no Reddit, X, YouTube, Hacker News e outros, e devolve um resumo com o que mais repercutiu.
- [MarkItDown](#markitdown): Converte PDF, Word, Excel, PowerPoint e HTML em Markdown, que é o formato que o agente lê melhor.
- [Modern Web Guidance](#modern-web-guidance): Skill oficial mantida pelas equipes do Chrome, Edge, Firefox e MDN que ensina o agente a usar os recursos atuais da web em vez de código antigo e pesado.
- [OpenMAIC](#openmaic): Transforma um PDF ou um tema numa sala de aula interativa, com professor e colegas de IA que explicam, perguntam e discutem com você.
- [Plannotator](#plannotator): Abre no navegador o plano, o documento ou o código que o agente fez, para você marcar trechos, comentar e mandar o retorno de volta para ele.
- [Postiz](#postiz): Agenda e publica posts em várias redes (Instagram, LinkedIn, TikTok, YouTube e outras), com um agente de IA que ajuda a criar e programar.
- [Superpowers](#superpowers): Método completo de desenvolvimento para o agente.
- [video-use](#video-use): Skill do Claude Code que edita vídeo conversando.
- [Whisper](#whisper): Transcreve áudio e vídeo localmente, em português e outras línguas, sem serviço externo.
- [whisper.cpp](#whispercpp): O Whisper reescrito para rodar rápido no Mac.
- [Yogurt](#yogurt): Anotações de reunião que ficam no computador.

## O que você quer fazer?

- [Ler, pesquisar e escrever](#ler-pesquisar-e-escrever) (11)
- [Transcrever e trabalhar com voz](#transcrever-e-trabalhar-com-voz) (7)
- [Criar e editar vídeo](#criar-e-editar-video) (26)
- [Design, apresentações e imagens](#design-apresentacoes-e-imagens) (13)
- [Deixar o design feito com IA mais bonito](#deixar-o-design-feito-com-ia-mais-bonito) (14)
- [Organizar o dia a dia](#organizar-o-dia-a-dia) (15)
- [Finanças, viagem e currículo](#financas-viagem-e-curriculo) (5)
- [Agentes e automação](#agentes-e-automacao) (17)
- [Cursos, área de membros e comunidade](#cursos-area-de-membros-e-comunidade) (3)
- [Construir apps e interfaces](#construir-apps-e-interfaces) (18)

## Ler, pesquisar e escrever

### DeepTutor

`App` · comece por esta · [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)

Tutor de IA pessoal: você coloca seus PDFs e materiais, e ele explica, responde dúvidas, monta exercícios e até aulas narradas em vídeo, lembrando o que você já estudou.

**Alternativa a:** NotebookLM

**Para que serve:**
- Estudar uma matéria a partir dos seus próprios livros e apostilas
- Tirar dúvida com explicação passo a passo e exercícios para treinar
- Ter um histórico do que já aprendeu e do que falta

**Como começar:** Baixe o app Open DeepTutor para Mac ou Windows na página de releases e configure o modelo na primeira abertura.

**Nível:** Fácil · **Precisa de:** Instalar e usar, Chave de API paga · **Licença:** Apache-2.0 · **Estrelas:** 65k · **Último push:** 02/12/2026 · **Situação:** Ativo

> **Atenção:** Precisa de um modelo de IA: chave de API, login com o plano do ChatGPT (via Codex) ou um modelo local. O app de Mac e Windows já vem com tudo, sem terminal.

### Firecrawl

`Terminal` · comece por esta · [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)

Lê sites inteiros e devolve o conteúdo limpo, em Markdown ou JSON, pronto para um agente usar.

**Para que serve:**
- Pesquisa de mercado: preços e recursos de concorrentes
- Documentação pública de API puxada para análise
- Acompanhar mudanças em sites que você monitora

**Como começar:** Sem instrução específica. Passe o link para a sua IA (Claude Code, Codex…) e peça para ela instalar: `https://github.com/firecrawl/firecrawl` Prefira a versão que roda na sua máquina, com Docker.

**Nível:** Avançado · **Precisa de:** Docker ou servidor · **Licença:** AGPL-3.0 · **Estrelas:** 198k · **Último push:** 03/11/2026 · **Situação:** Ativo

> **Atenção:** Licença AGPL: uso próprio tudo bem, mas não pode ir dentro de um produto que seja vendido.

### Humanizer

`Skill` · comece por esta · [blader/humanizer](https://github.com/blader/humanizer)

Skill que reescreve texto gerado por IA para soar como uma pessoa escreveu, sem mudar o que ele diz. Usa o guia da Wikipedia de sinais de escrita por IA (26 padrões).

**Para que serve:**
- Post do LinkedIn sem cara de texto de chatbot
- Revisar e-mail, apresentação e documento antes de mandar
- Corrigir vícios como "não é só X, é Y" e frases de efeito no fim

**Como começar:** No Claude Code: `/plugin marketplace add blader/humanizer` e `/plugin install humanizer@humanizer`. Depois, `/humanizer` com o texto.

**Nível:** Médio · **Precisa de:** Claude Code · **Licença:** MIT · **Estrelas:** 66k · **Último push:** 28/10/2026 · **Situação:** Ativo

> **Atenção:** O objetivo é ler melhor, não enganar detector de IA: os próprios autores dizem que os detectores ainda marcam a maior parte.

### last30days

`Skill` · comece por esta · [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)

Skill que pesquisa o que as pessoas falaram de um tema nos últimos 30 dias no Reddit, X, YouTube, Hacker News e outros, e devolve um resumo com o que mais repercutiu.

**Para que serve:**
- Chegar numa reunião sabendo o que a pessoa ou a empresa andou fazendo e dizendo no último mês
- Descobrir o que a comunidade está achando de uma ferramenta antes de adotar
- Acompanhar um assunto que muda toda semana, como IA

**Como começar:** No Claude Code: `/plugin marketplace add mvanhorn/last30days-skill` e depois `/plugin install last30days`. Para usar: `/last30days <tema>`.

**Nível:** Médio · **Precisa de:** Claude Code, Terminal · **Licença:** MIT · **Estrelas:** 79k · **Último push:** 01/12/2026 · **Situação:** Ativo

> **Atenção:** Reddit, Hacker News e GitHub funcionam sem configurar nada; X, YouTube e TikTok pedem um passo a mais no assistente de configuração. Ele oferece pesquisar com a sua conta logada do Reddit: só aceite se quiser.

### MarkItDown

`Terminal` · comece por esta · [microsoft/markitdown](https://github.com/microsoft/markitdown)

Converte PDF, Word, Excel, PowerPoint e HTML em Markdown, que é o formato que o agente lê melhor.

**Para que serve:**
- Manual ou especificação de API em PDF vira texto para o agente analisar
- Planilha lida e resumida sem abrir o Excel
- Apresentações antigas viram texto pesquisável

**Como começar:** No terminal: `pip install "markitdown[all]"` e depois `markitdown arquivo.pdf > arquivo.md`.

**Nível:** Médio · **Precisa de:** Terminal · **Licença:** MIT · **Estrelas:** 194k · **Último push:** 28/10/2026 · **Situação:** Ativo

### OpenMAIC

`App` · comece por esta · [THU-MAIC/OpenMAIC](https://github.com/THU-MAIC/OpenMAIC)

Transforma um PDF ou um tema numa sala de aula interativa, com professor e colegas de IA que explicam, perguntam e discutem com você.

**Para que serve:**
- Estudar um material de forma ativa, como numa aula, em vez de só ler
- Gerar uma aula completa sobre um tema em poucos minutos
- Exportar a aula em vídeo ou arquivo para revisar depois

**Como começar:** Teste na demonstração em open.maic.chat. Para instalar, siga o "Quick start" do README.

**Nível:** Fácil · **Precisa de:** Navegador, Chave de API paga · **Licença:** MIT · **Estrelas:** 46k · **Último push:** 02/12/2026 · **Situação:** Ativo

> **Atenção:** Feito pela Universidade Tsinghua. Instalar no seu computador dá trabalho (pnpm, Docker e chaves de IA); para conhecer, use a demonstração online.

### Anki MCP Server

`MCP` · [ankimcp/anki-mcp-server](https://github.com/ankimcp/anki-mcp-server)

Liga o Claude ao Anki, o app de flashcards com repetição espaçada: você conversa e ele cria, revisa e organiza os seus cartões.

**Para que serve:**
- Pedir ao Claude para transformar um texto ou aula em flashcards
- Revisar e corrigir cartões antigos conversando
- Estudar com o Claude fazendo as perguntas dos seus cartões

**Como começar:** No Anki, instale o complemento AnkiMCP (código 124672614 em Ferramentas > Complementos) e siga o guia em ankimcp.ai para ligar ao Claude.

**Nível:** Médio · **Precisa de:** Instalar e usar, Claude Code · **Licença:** MIT · **Estrelas:** 589 · **Último push:** 29/11/2026 · **Situação:** Ativo

> **Atenção:** Precisa do Anki aberto no computador. O caminho mais simples é o complemento AnkiMCP dentro do próprio Anki, sem instalar Node.

### KnowNote

`App` · [mrsibe/KnowNote](https://github.com/mrsibe/KnowNote)

Espaço de pesquisa no seu computador: importa PDF, Word, PowerPoint e páginas da web e deixa você conversar com esse material, com o modelo de IA que escolher.

**Alternativa a:** NotebookLM

**Para que serve:**
- Fazer perguntas sobre os seus documentos sem subir nada para a nuvem
- Juntar o material de um estudo ou projeto num lugar só
- Usar um modelo local pelo Ollama para ficar 100% offline

**Como começar:** Baixe o app na página de releases, abra e configure o modelo de IA.

**Nível:** Fácil · **Precisa de:** Instalar e usar, Chave de API paga · **Licença:** GPL-3.0 · **Estrelas:** 1,2k · **Último push:** 02/10/2026 · **Situação:** Ativo

> **Atenção:** Não vem com modelo de IA: você liga uma chave de API ou um modelo local (Ollama). Só a pergunta enviada ao modelo sai do computador.

### Marketing Skills

`Skill` · [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)

Pacote de skills de marketing para o Claude Code: conversão, copy, SEO, analytics e growth.

**Para que serve:**
- Melhorar bio, chamadas e texto de lançamento de um perfil ou produto
- Revisar uma landing page com olhar de conversão

**Como começar:** Sem instrução específica. Passe o link para a sua IA (Claude Code, Codex…) e peça para ela instalar: `https://github.com/coreyhaines31/marketingskills`

**Nível:** Médio · **Precisa de:** Claude Code · **Licença:** MIT · **Estrelas:** 61k · **Último push:** 18/11/2026 · **Situação:** Ativo

### Papermorph

`Skill` · [DozenTwelve/Papermorph](https://github.com/DozenTwelve/Papermorph)

Skill que transforma um livro ou apostila em aulas narradas e interativas na web, histórias em filmes de fantoche de papel e livros em documentários curtos.

**Para que serve:**
- Transformar um livro didático em aulas com narração e exercícios
- Fazer um filme infantil narrado a partir de uma história
- Criar um site explorável sobre um livro ou artigo

**Como começar:** No terminal: `npx skills add DozenTwelve/Papermorph --skill papermorph --agent claude-code`.

**Nível:** Médio · **Precisa de:** Claude Code, Terminal · **Licença:** MIT · **Estrelas:** 2,6k · **Último push:** 01/12/2026 · **Situação:** Novo

> **Atenção:** Precisa de uv, ffmpeg e dos navegadores do Playwright. A narração usa Edge TTS (online) ou Kokoro (no computador). Use com material que você tem direito de adaptar.

### global-law

`Dados` · [lexifina/global-law](https://github.com/lexifina/global-law)

As leis do mundo num repositório git: qualquer artigo, de qualquer país, em qualquer data, com a lei que escreveu cada palavra.

**Para que serve:**
- Ver como um artigo de lei mudou ao longo do tempo
- Dar ao agente a lei exata como fonte de uma análise

**Como começar:** Abra o repositório e navegue até a pasta do país e do artigo que quer consultar.

**Nível:** Fácil · **Precisa de:** Só consultar · **Licença:** CC0 · **Estrelas:** 2,1k · **Último push:** 18/11/2026 · **Situação:** Ativo

> **Atenção:** Conferir se o Brasil está coberto antes de contar com ele.


## Transcrever e trabalhar com voz

### Handy

`App` · comece por esta · [cjpais/Handy](https://github.com/cjpais/Handy)

Ditado por voz que roda inteiro no computador: aperta um atalho, fala, solta, e o texto aparece em qualquer campo onde o cursor estiver. O áudio não sai da máquina.

**Alternativa a:** Wispr Flow e o Ditado do Mac

**Para que serve:**
- Escrever e-mail, mensagem e descrição de tarefa falando em vez de digitar
- Ditar texto com dado sensível sem mandar o áudio para a nuvem
- Rascunhar um texto longo e depois pedir para a IA arrumar

**Como começar:** Baixe em handy.computer (no Mac, também `brew install --cask handy`), dê as permissões e escolha o atalho de gravar.

**Nível:** Fácil · **Precisa de:** Instalar e usar · **Licença:** MIT · **Estrelas:** 40k · **Último push:** 25/11/2026 · **Situação:** Ativo

> **Atenção:** Na primeira vez, pede permissão de microfone e de acessibilidade (para colar o texto nos outros apps). Escolha o modelo: o Parakeet é leve; o Whisper Turbo erra menos.

### Whisper

`Modelo` · comece por esta · [openai/whisper](https://github.com/openai/whisper)

Transcreve áudio e vídeo localmente, em português e outras línguas, sem serviço externo.

**Para que serve:**
- Gravação de reunião vira transcrição e depois ata
- Aulas e treinamentos viram material de consulta
- Entrevistas transcritas sem o áudio sair do Mac

**Como começar:** No terminal: `pip install -U openai-whisper` e depois `whisper gravacao.mp3 --language Portuguese`.

**Nível:** Médio · **Precisa de:** Terminal · **Licença:** MIT · **Estrelas:** 112k · **Último push:** 31/08/2026 · **Situação:** Ativo

### whisper.cpp

`Terminal` · comece por esta · [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp)

O Whisper reescrito para rodar rápido no Mac. Transcreve e gera legenda SRT com o tempo de cada palavra.

**Para que serve:**
- Transcrever uma gravação e sincronizar cada animação com a fala
- Legenda automática para vídeo de tutorial
- Transcrever reunião mais rápido que o Whisper original no Mac

**Como começar:** No Mac: `brew install whisper-cpp`. Depois, peça ao Claude Code para transcrever um arquivo com ele.

**Nível:** Médio · **Precisa de:** Terminal · **Licença:** MIT · **Estrelas:** 55k · **Último push:** 05/11/2026 · **Situação:** Ativo

### GPT-SoVITS

`App` · [RVC-Boss/GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS)

Transforma texto em fala e clona uma voz a partir de cerca de 1 minuto de áudio.

**Alternativa a:** ElevenLabs (clonagem de voz)

**Para que serve:**
- Narração de vídeos sem precisar gravar
- Áudio de tutorial atualizado sem regravar a cada versão

**Como começar:** Sem instrução específica. Passe o link para a sua IA (Claude Code, Codex…) e peça para ela instalar: `https://github.com/RVC-Boss/GPT-SoVITS` Precisa de placa de vídeo Nvidia.

**Nível:** Avançado · **Precisa de:** Terminal, GPU · **Licença:** MIT · **Estrelas:** 65k · **Último push:** 31/10/2026 · **Situação:** Ativo

> **Atenção:** Só clonar a voz de alguém com o consentimento da pessoa.

### Kokoro

`Modelo` · [hexgrad/kokoro](https://github.com/hexgrad/kokoro)

Modelo leve de voz (82 milhões de parâmetros) que transforma texto em fala com boa qualidade e roda no computador.

**Para que serve:**
- Narração rápida para vídeo curto
- Locução de teste antes de gravar a sua voz

**Como começar:** No terminal: `pip install kokoro` e peça ao Claude Code um script que leia um texto em voz alta.

**Nível:** Médio · **Precisa de:** Terminal · **Licença:** Apache-2.0 · **Estrelas:** 10,2k · **Último push:** 06/08/2025 · **Situação:** Estável

> **Atenção:** Sem atualização no repositório desde ago/2025, mas o modelo é estável e outras ferramentas, como o huashu-motion, usam.

### VoiceStudio

`App` · [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio)

Estúdio de voz que roda no computador, alternativa local à ElevenLabs: clona e cria vozes, dubla vídeo, dita, transcreve e narra em 646 línguas.

**Alternativa a:** ElevenLabs

**Para que serve:**
- Dublar um vídeo para inglês ou espanhol mantendo o tempo da fala
- Narração com uma voz criada a partir de uma descrição
- Ditado e transcrição sem o áudio sair do Mac

**Como começar:** Baixe o app em voicestudio.sh e escolha no gerenciador só os modelos que vai usar.

**Nível:** Fácil · **Precisa de:** Instalar e usar · **Licença:** AGPL-3.0 · **Estrelas:** 104k · **Último push:** 08/11/2026 · **Situação:** Ativo

> **Atenção:** AGPL, e trabalho pago para cliente pede a licença Pro. Faz mais que o GPT-SoVITS e tem interface: preferir este. Clonar voz só com consentimento.

### Note67

`App` · [ZapYap-com/note67](https://github.com/ZapYap-com/note67)

Assistente de notas de reunião que grava, transcreve com o Whisper e resume com IA, tudo no seu computador, sem mandar áudio para fora.

**Alternativa a:** Granola e Otter

**Para que serve:**
- Ter a transcrição e o resumo de uma reunião sem usar serviço na nuvem
- Gravar reuniões com assunto sigiloso
- Tirar a lista de tarefas de uma conversa

**Como começar:** Baixe o app para Mac ou Windows na página de releases, escolha o modelo de transcrição recomendado e grave.

**Nível:** Fácil · **Precisa de:** Instalar e usar · **Licença:** AGPL-3.0 · **Estrelas:** 229 · **Último push:** 01/12/2026 · **Situação:** Novo

> **Atenção:** Projeto pequeno e novo. Para resumos e tarefas precisa do Ollama rodando; só a transcrição funciona sem ele. Avise as pessoas antes de gravar.


## Criar e editar vídeo

### claude-video (/watch)

`Skill` · comece por esta · **testado pelo PW** · [bradautomates/claude-video](https://github.com/bradautomates/claude-video)

Dá ao Claude a capacidade de assistir um vídeo: baixa, extrai quadros com horário e transcreve, e entrega tudo para ele analisar.

**Para que serve:**
- Mandar o link de um vídeo do YouTube e o Claude resumir, citar trechos e mostrar o que aparece na tela
- Achar o nome de um repositório ou site que aparece na tela do vídeo
- Revisar o seu próprio vídeo antes de publicar

**Como começar:** No Claude Code: `/plugin marketplace add bradautomates/claude-video` e `/plugin install watch@claude-video`. Depois, mande o link do vídeo e a pergunta.

**Nível:** Médio · **Precisa de:** Claude Code · **Licença:** MIT · **Estrelas:** 21k · **Último push:** 25/09/2026 · **Situação:** Ativo

> **Atenção:** Funciona sem chave de API, usando a legenda do vídeo e quadros da tela. Precisa de Python 3.10 ou mais novo, ffmpeg, yt-dlp e, para o YouTube, o Deno. Para ler texto pequeno na tela, peça um trecho curto em resolução maior.

### FFmpeg Skill

`Skill` · comece por esta · [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)

Dá ao agente de código um editor de vídeo local: 42 ferramentas do FFmpeg para cortar, legendar, reenquadrar, ajustar volume e exportar no formato de cada rede.

**Para que serve:**
- Pedir em português "corta do minuto 2 ao 5 e põe legenda"
- Transformar um vídeo horizontal em vertical para Reels e Shorts
- Padronizar volume e formato de vários vídeos de uma vez

**Como começar:** No terminal: `npx ffmpeg-skill setup`. Depois, peça a edição ao agente apontando o arquivo de vídeo.

**Nível:** Médio · **Precisa de:** Claude Code, Terminal · **Licença:** MIT · **Estrelas:** 13k · **Último push:** 01/12/2026 · **Situação:** Ativo

> **Atenção:** O instalador coloca a skill em todos os agentes que achar e instala o FFmpeg pelo Homebrew se faltar. Precisa de Node 16+ e Python 3.10+.

### Hyperframes

`Terminal` · comece por esta · **testado pelo PW** · [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)

Transforma HTML em vídeo. O agente escreve as animações em código e ele renderiza o arquivo final.

**Para que serve:**
- Motor de várias skills de vídeo para o Claude Code
- Vídeo de tutorial com animação no ritmo da fala
- Abertura e vinheta para apresentação e posts

**Como começar:** Com o Node 22 instalado, rode `npx hyperframes` no terminal ou peça ao Claude Code para montar o vídeo com ele.

**Nível:** Médio · **Precisa de:** Terminal · **Licença:** Apache-2.0 · **Estrelas:** 79k · **Último push:** 05/11/2026 · **Situação:** Ativo

### video-use

`Skill` · comece por esta · [browser-use/video-use](https://github.com/browser-use/video-use)

Skill do Claude Code que edita vídeo conversando: você coloca as gravações numa pasta, pede o vídeo e recebe o arquivo final.

**Para que serve:**
- Gravação de tutorial sem "éé", pausas e falsos começos
- Legenda no seu estilo e correção de cor automáticas
- Animações por cima feitas com o Hyperframes

**Como começar:** No Claude Code, cole: "Set up https://github.com/browser-use/video-use for me." Ele instala e pede a chave da ElevenLabs.

**Nível:** Médio · **Precisa de:** Claude Code, Chave de API paga · **Licença:** MIT · **Estrelas:** 30k · **Último push:** 08/10/2026 · **Situação:** Ativo

> **Atenção:** Transcreve pela ElevenLabs, que é paga e manda o áudio para fora do computador. Evite em gravação com dado sensível.

### auto-editor

`Terminal` · [WyattBlue/auto-editor](https://github.com/WyattBlue/auto-editor)

Corta sozinho os silêncios e as pausas de um vídeo gravado.

**Para que serve:**
- Limpar a gravação de um tutorial antes de montar o vídeo
- Enxugar gravação de reunião ou demo antes de compartilhar

**Como começar:** No terminal: `pip install auto-editor` e depois `auto-editor gravacao.mp4`.

**Nível:** Médio · **Precisa de:** Terminal · **Licença:** Domínio público · **Estrelas:** 5,8k · **Último push:** 05/11/2026 · **Situação:** Ativo

### BridgeClip

`App` · [bridge-mind/bridgeclip](https://github.com/bridge-mind/bridgeclip)

App de computador que pega um vídeo longo (arquivo, YouTube ou Twitch), acha os melhores momentos e corta sozinho em clipes verticais legendados.

**Alternativa a:** Opus Clip

**Para que serve:**
- Transformar uma live ou um podcast em cortes para Reels, Shorts e TikTok
- Revisar e ajustar os cortes sugeridos antes de exportar
- Legendar os clipes automaticamente

**Como começar:** Baixe o app na página de Releases do repositório, cole a chave do OpenRouter no primeiro acesso e adicione um vídeo.

**Nível:** Fácil · **Precisa de:** Instalar e usar, Chave de API paga · **Licença:** MIT · **Estrelas:** 483 · **Último push:** 01/10/2026 · **Situação:** Novo

> **Atenção:** Precisa de chave do OpenRouter com crédito: cada vídeo processado tem custo.

### Cap

`App` · [CapSoftware/Cap](https://github.com/CapSoftware/Cap)

Gravador de tela aberto, alternativa ao Loom: grava, edita e gera um link para compartilhar.

**Alternativa a:** Loom

**Para que serve:**
- Gravar demo de produto ou tutorial com a sua câmera no canto
- Mandar explicação gravada em vez de marcar reunião

**Como começar:** Baixe o app em cap.so e grave a primeira tela.

**Nível:** Fácil · **Precisa de:** Instalar e usar · **Licença:** Mista · **Estrelas:** 25k · **Último push:** 18/11/2026 · **Situação:** Ativo

> **Atenção:** Licença mista: parte é MIT, o resto tem termos próprios. Conferir antes de uso comercial.

### DaVinci Resolve MCP

`MCP` · [samuelgursky/davinci-resolve-mcp](https://github.com/samuelgursky/davinci-resolve-mcp)

Deixa o Claude controlar o DaVinci Resolve, um editor profissional: linha do tempo, cortes, cor e exportação.

**Para que serve:**
- Edição de nível profissional comandada por conversa, para vídeo de lançamento
- Ajuste fino depois que o video-use fizer o primeiro corte

**Como começar:** Sem instrução específica. Passe o link para a sua IA (Claude Code, Codex…) e peça para ela instalar: `https://github.com/samuelgursky/davinci-resolve-mcp` Precisa do DaVinci Resolve instalado.

**Nível:** Médio · **Precisa de:** Claude Code, DaVinci Resolve · **Licença:** MIT · **Estrelas:** 4k · **Último push:** 05/11/2026 · **Situação:** Ativo

> **Atenção:** A descrição cita o Resolve Studio, que é a versão paga. Confirmar se funciona na versão grátis antes de instalar.

### Fluxo de edição

`Skill` · [LeiteZ/fluxo-de-edicao](https://github.com/LeiteZ/fluxo-de-edicao)

Skill do Claude Code, em português, que não edita o vídeo: ela entrevista você, analisa vídeos de referência que você gosta e escreve as suas próprias skills de edição, uma por etapa.

**Para que serve:**
- Montar um fluxo de edição no seu estilo: cortes, animação, movimento de câmera e efeito sonoro
- Ganhar uma skill "/editar" que guia cada vídeo novo etapa por etapa
- Aproveitar os cuidados com Hyperframes e com a entrega para o Premiere que vêm nos guias

**Como começar:** No Claude Code, peça: "Instala esta skill para mim: https://github.com/LeiteZ/fluxo-de-edicao". Depois, `/fluxo-de-edicao`.

**Nível:** Médio · **Precisa de:** Claude Code · **Licença:** MIT · **Estrelas:** 53 · **Último push:** 04/11/2026 · **Situação:** Novo

> **Atenção:** Projeto de 4 dias, feito por uma pessoa. É só texto, então dá para ler o SKILL.md antes de instalar e conferir o que ele vai pedir para instalar.

### huashu-motion

`Skill` · [alchaincyf/huashu-motion](https://github.com/alchaincyf/huashu-motion)

Faz filmes de lançamento de produto com o agente, inclusive a trilha: compõe a música no computador, com instrumentos reais, e coloca efeito sonoro em cada movimento.

**Para que serve:**
- Vídeo de lançamento de 30 segundos a partir do site do produto
- Trilha original sem pagar banco de música
- Apontar para o quadro do vídeo e pedir a mudança ali

**Como começar:** Sem instrução específica. Passe o link para a sua IA (Claude Code, Codex…) e peça para ela instalar: `https://github.com/alchaincyf/huashu-motion`

**Nível:** Médio · **Precisa de:** Claude Code · **Licença:** MIT · **Estrelas:** 2,9k · **Último push:** 16/11/2026 · **Situação:** Ativo

> **Atenção:** Documentação principalmente em chinês.

### Lemo-Opuscar

`Skill` · [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar)

Caixa de estilos de filme feitos em código: 99 estilos prontos, cada um com um prompt de estilo e um filme de exemplo feito só com código, sem modelo de vídeo.

**Para que serve:**
- Escolher um estilo pronto em vez de começar do zero
- Criar e guardar um estilo seu para usar em todos os vídeos

**Como começar:** Sem instrução específica. Passe o link para a sua IA (Claude Code, Codex…) e peça para ela instalar: `https://github.com/lemomo-ai/lemo-opuscar`

**Nível:** Médio · **Precisa de:** Claude Code · **Licença:** MIT + CC BY-NC · **Estrelas:** 18k · **Último push:** 17/11/2026 · **Situação:** Ativo

> **Atenção:** Código MIT; os textos dos estilos são CC BY-NC, mas liberados para fazer os próprios filmes, inclusive pagos. Não pode revender os estilos.

### MoneyPrinterTurbo

`App` · [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo)

Gera vídeos curtos a partir de um tema: escreve o roteiro, narra, busca imagens, coloca legenda e música e entrega o vídeo pronto, inclusive vários de uma vez.

**Para que serve:**
- Produzir vídeos curtos para Reels, Shorts e TikTok em quantidade
- Testar formatos de vídeo sem gravar nada
- Fazer vídeos explicativos simples a partir de um texto

**Como começar:** Siga a instalação do README (Docker ou Python) e abra a tela no navegador; cadastre a chave da IA nas configurações.

**Nível:** Médio · **Precisa de:** Chave de API paga, Terminal · **Licença:** MIT · **Estrelas:** 147k · **Último push:** 01/12/2026 · **Situação:** Ativo

> **Atenção:** O nome é marketing, não promessa de renda. Precisa de chave de uma IA para o roteiro. O README é quase todo em chinês e tem vários links de afiliado de provedores.

### MoviePy

`Biblioteca` · [Zulko/moviepy](https://github.com/Zulko/moviepy)

Biblioteca Python para editar vídeo por script: cortar, juntar, pôr trilha e texto. O Claude escreve o script.

**Para que serve:**
- Mesmo modelo de vídeo aplicado a vários temas, sem editar um por um
- Juntar abertura, gravação e encerramento padrão automaticamente

**Como começar:** No terminal: `pip install moviepy` e peça ao Claude Code um script para cortar e juntar os seus vídeos.

**Nível:** Avançado · **Precisa de:** Programar · **Licença:** MIT · **Estrelas:** 15k · **Último push:** 26/08/2026 · **Situação:** Ativo

### OpenShorts

`App` · [mutonby/openshorts](https://github.com/mutonby/openshorts)

Corta vídeos longos em cortes verticais para Shorts, Reels e TikTok, escolhendo os melhores momentos e seguindo o rosto de quem fala. Também cria vídeos com atores de IA.

**Alternativa a:** OpusClip

**Para que serve:**
- Transformar uma live, palestra ou podcast em vários cortes curtos
- Gerar título, legenda e miniatura para o YouTube
- Testar vídeos de anúncio com atores de IA

**Como começar:** Clone o repositório, coloque suas chaves no arquivo de configuração e suba com `docker compose up`.

**Nível:** Avançado · **Precisa de:** Docker ou servidor, Chave de API paga · **Licença:** MIT · **Estrelas:** 10,2k · **Último push:** 03/12/2026 · **Situação:** Ativo

> **Atenção:** Para rodar no seu computador precisa de Docker, 8 GB de memória e chaves próprias (Gemini, ElevenLabs e fal.ai). Existe uma versão paga na nuvem, que não é necessária.

### rea-video

`Skill` · [JuneYaooo/rea-video](https://github.com/JuneYaooo/rea-video)

Desmonta qualquer vídeo plano a plano: diz se cada trecho foi filmado, gerado por IA ou feito em código, e como refazer.

**Para que serve:**
- Entender como foi feito um vídeo de referência
- Transformar a análise num roteiro para recriar no seu estilo

**Como começar:** No Claude Code, peça: "Install https://github.com/JuneYaooo/rea-video, then break down this video:" e o caminho do vídeo.

**Nível:** Médio · **Precisa de:** Claude Code · **Licença:** Apache-2.0 · **Estrelas:** 10,5k · **Último push:** 18/11/2026 · **Situação:** Ativo

### reanimate

`Skill` · [NiazMorshed2007/reanimate](https://github.com/NiazMorshed2007/reanimate)

Skill que desmonta uma animação quadro a quadro, recria em código e prova que a cópia se mexe igual.

**Para que serve:**
- Reproduzir uma animação de interface que você viu num site ou app
- Aprender o tempo e a curva de um movimento bem feito

**Como começar:** Sem instrução específica. Passe o link para a sua IA (Claude Code, Codex…) e peça para ela instalar: `https://github.com/NiazMorshed2007/reanimate`

**Nível:** Médio · **Precisa de:** Claude Code · **Licença:** MIT · **Estrelas:** 1,8k · **Último push:** 31/10/2026 · **Situação:** Ativo

> **Atenção:** Usar como estudo, não para copiar o trabalho de alguém sem crédito.

### shorts-kit

`Skill` · [howznguyen/shorts-kit](https://github.com/howznguyen/shorts-kit)

Kit para fazer vídeos verticais narrados (TikTok, Shorts, Reels) com o agente: mais de 20 roteiros prontos, conferência de fatos e efeitos sonoros livres.

**Para que serve:**
- Explicar um conceito em 60 segundos com narração e animação
- Série de vídeos curtos com o mesmo formato

**Como começar:** Sem instrução específica. Passe o link para a sua IA (Claude Code, Codex…) e peça para ela instalar: `https://github.com/howznguyen/shorts-kit`

**Nível:** Médio · **Precisa de:** Claude Code · **Licença:** MIT · **Estrelas:** 190 · **Último push:** 09/11/2026 · **Situação:** Novo

> **Atenção:** Usa o Remotion, que é grátis para pessoa física. Projeto de nov/2026.

### Textream

`App` · [f/textream](https://github.com/f/textream)

Teleprompter gratuito para Mac, iPhone e iPad que acompanha a sua voz: destaca cada palavra que você fala e pausa quando você para.

**Alternativa a:** teleprompters pagos

**Para que serve:**
- Gravar vídeo ou aula olhando para a câmera sem decorar o texto
- Apresentar em reunião com o roteiro numa janelinha no topo da tela
- Gravar no iPhone com o texto perto da câmera

**Como começar:** Baixe grátis na App Store (Mac, iPhone e iPad) ou o .dmg na página de Releases do GitHub.

**Nível:** Fácil · **Precisa de:** Instalar e usar · **Licença:** MIT · **Estrelas:** 4,5k · **Último push:** 30/11/2026 · **Situação:** Ativo

> **Atenção:** Só Mac, iPhone e iPad.

### video-shotcraft

`Skill` · [Vincentwei1021/video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft)

Skill para o Claude Code ou o Codex fazer um vídeo promocional do seu produto: captura as suas telas de verdade, escolhe os movimentos de câmera, monta o roteiro e entrega um MP4 que você ainda pode editar.

**Para que serve:**
- Fazer o vídeo de lançamento de um produto ou de uma funcionalidade
- Transformar prints do sistema em vídeo com movimento e trilha
- Ter mais de 100 movimentos prontos para escolher, sem saber edição

**Como começar:** Peça ao Claude Code: "instale a skill https://github.com/Vincentwei1021/video-shotcraft e faça um vídeo promocional do meu produto".

**Nível:** Médio · **Precisa de:** Claude Code, Terminal · **Licença:** Apache-2.0 · **Estrelas:** 24k · **Último push:** 29/11/2026 · **Situação:** Ativo

> **Atenção:** Usa o Remotion para gerar o vídeo, que é pago para empresas com mais de 3 funcionários. O README tem links patrocinados de provedores de IA; nenhum é obrigatório.

### freefield

`App` · [neuregex/freefield](https://github.com/neuregex/freefield)

Versão aberta do Higgsfield em cima do ComfyUI: 120 apps de imagem, vídeo, efeitos e áudio, todos com modelos abertos.

**Alternativa a:** Higgsfield e Runway

**Para que serve:**
- Gerar vídeo a partir de foto, como no Higgsfield, sem assinatura

**Como começar:** Sem instrução específica. Passe o link para a sua IA (Claude Code, Codex…) e peça para ela instalar: `https://github.com/neuregex/freefield` Precisa de GPU própria ou alugada.

**Nível:** Avançado · **Precisa de:** GPU, Docker ou servidor · **Licença:** MIT · **Estrelas:** 1,6k · **Último push:** 18/11/2026 · **Situação:** Ativo

> **Atenção:** Precisa de GPU: alugada por hora (Modal, RunPod) ou própria. Não roda bem no Mac.

### LLPlayer

`App` · [umlx5h/LLPlayer](https://github.com/umlx5h/LLPlayer)

Player de vídeo para aprender idiomas: mostra duas legendas ao mesmo tempo, gera legenda com IA para qualquer vídeo e traduz em tempo real.

**Para que serve:**
- Aprender inglês vendo série ou vídeo com legenda nos dois idiomas
- Gerar legenda para vídeo que não tem
- Consultar uma palavra da legenda sem pausar

**Como começar:** Baixe a versão mais recente na página de releases e abra um vídeo.

**Nível:** Fácil · **Precisa de:** Instalar e usar, Só Windows · **Licença:** GPL-3.0 · **Estrelas:** 4,8k · **Último push:** 05/11/2026 · **Situação:** Só Windows

> **Atenção:** Só funciona no Windows 10 e 11. A tradução pode usar Google, DeepL, OpenAI ou um modelo local.

### LosslessCut

`App` · [mifi/lossless-cut](https://github.com/mifi/lossless-cut)

Corta trechos de vídeo e áudio sem recodificar, então não perde qualidade e é instantâneo. Edição manual.

**Alternativa a:** Cortes rápidos no Premiere ou no CapCut

**Para que serve:**
- Tirar o começo e o fim de uma gravação de reunião ou demo antes de compartilhar

**Como começar:** Baixe em losslesscut.app, abra o vídeo e marque o trecho que quer manter.

**Nível:** Fácil · **Precisa de:** Instalar e usar · **Licença:** GPL-2.0 · **Estrelas:** 46k · **Último push:** 03/11/2026 · **Situação:** Ativo

### OpenCut

`App` · [OpenCut-app/OpenCut](https://github.com/OpenCut-app/OpenCut)

Editor de vídeo aberto e gratuito, no estilo do CapCut. A edição é manual, sem o Claude.

**Alternativa a:** CapCut

**Para que serve:**
- Ajuste manual rápido num vídeo que o Claude já montou

**Como começar:** Abra opencut.app no navegador e arraste um vídeo para começar.

**Nível:** Fácil · **Precisa de:** Navegador · **Licença:** MIT · **Estrelas:** 97k · **Último push:** 24/09/2026 · **Situação:** Ativo

### raea

`Terminal` · [shinyobjectz/raea](https://github.com/shinyobjectz/raea)

Motor que renderiza vídeo, motion, 3D e jogos escritos em React e TypeScript, na GPU do computador.

**Para que serve:**
- Cenas 3D e animações pesadas que o Hyperframes não dá conta

**Como começar:** Sem instrução específica. Passe o link para a sua IA (Claude Code, Codex…) e peça para ela instalar: `https://github.com/shinyobjectz/raea` Precisa de placa de vídeo.

**Nível:** Avançado · **Precisa de:** Terminal, GPU · **Licença:** FSL-1.1 · **Estrelas:** 2,8k · **Último push:** 18/11/2026 · **Situação:** Ativo

> **Atenção:** Licença FSL 1.1: uso comum liberado, mas não pode virar produto concorrente; vira Apache depois de 2 anos.

### Remotion

`Biblioteca` · [remotion-dev/remotion](https://github.com/remotion-dev/remotion)

Faz vídeo com código React. Cumpre o mesmo papel do Hyperframes.

**Para que serve:**
- Alternativa ao Hyperframes, caso algum dia ele deixe de atender

**Como começar:** No terminal: `npx create-video@latest` cria um projeto de vídeo em React.

**Nível:** Avançado · **Precisa de:** Programar · **Licença:** Licença própria · **Estrelas:** 71k · **Último push:** 05/11/2026 · **Situação:** Ativo

> **Atenção:** Licença própria: grátis para pessoa física e empresa pequena. Empresa maior precisa de licença paga.

### Remotion Skills

`Skill` · [remotion-dev/skills](https://github.com/remotion-dev/skills)

Skills oficiais do Remotion para o agente criar vídeo em React.

**Para que serve:**
- Criar vídeo em React com o agente, se você usa o Remotion

**Como começar:** Sem instrução específica. Passe o link para a sua IA (Claude Code, Codex…) e peça para ela instalar: `https://github.com/remotion-dev/skills`

**Nível:** Médio · **Precisa de:** Claude Code · **Licença:** Sem licença · **Estrelas:** 7,5k · **Último push:** 18/11/2026 · **Situação:** Ativo

> **Atenção:** Sem licença declarada no repositório. O Remotion é grátis para pessoa física; empresa maior paga.


## Design, apresentações e imagens

### Diagram Design

`Skill` · comece por esta · [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)

Skill que faz o agente desenhar diagramas com cara de revista: arquitetura, fluxo, sequência, quadrante, linha do tempo e mais 52 tipos, cada um num arquivo HTML que abre com dois cliques.

**Alternativa a:** Mermaid e draw.io

**Para que serve:**
- Explicar um sistema ou um processo com um diagrama bonito sem abrir ferramenta de desenho
- Fazer diagramas com as cores e fontes da sua marca, copiadas do seu site
- Redesenhar diagramas feitos no draw.io, Mermaid ou Excalidraw e exportar em PNG

**Como começar:** No Claude Code: `/plugin marketplace add cathrynlavery/diagram-design` e depois `/plugin install diagram-design@diagram-design`. Em outros agentes: `npx skills add cathrynlavery/diagram-design`.

**Nível:** Médio · **Precisa de:** Claude Code, Terminal · **Licença:** MIT · **Estrelas:** 77k · **Último push:** 01/12/2026 · **Situação:** Ativo

> **Atenção:** Funciona também no Codex, Cursor e Copilot. Não tem servidor nem coleta de dados; o diagrama só busca as fontes no Google Fonts quando é aberto. Só instale pelo repositório oficial: há cópias com o mesmo nome.

### App Store Screenshots

`Skill` · [ParthJadhav/app-store-screenshots](https://github.com/ParthJadhav/app-store-screenshots)

Skill que monta para você um editor de imagens de divulgação do app para a App Store e o Google Play, com moldura de aparelho real e exportação em todos os tamanhos exigidos.

**Alternativa a:** Figma e geradores pagos de screenshots

**Para que serve:**
- Fazer as imagens da loja de um app sem abrir o Figma
- Exportar de uma vez todos os tamanhos de iPhone, iPad e Android
- Fazer as imagens em vários idiomas

**Como começar:** No terminal: `npx skills add ParthJadhav/app-store-screenshots -a claude-code` e peça ao agente as imagens da loja do seu app.

**Nível:** Médio · **Precisa de:** Claude Code, Terminal · **Licença:** MIT · **Estrelas:** 8,1k · **Último push:** 07/11/2026 · **Situação:** Ativo

> **Atenção:** Cria um projeto Next.js na pasta: rode numa pasta separada, não dentro do código do seu app.

### ComfyUI

`App` · [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI)

Gera imagens com IA no próprio computador, montando o processo em blocos ligados.

**Alternativa a:** Midjourney

**Para que serve:**
- Imagens para posts no LinkedIn e capas de apresentação
- Ilustrações para tutoriais e páginas

**Como começar:** Baixe o app para computador em comfy.org e comece por um dos modelos prontos de fluxo.

**Nível:** Avançado · **Precisa de:** Instalar e usar, GPU · **Licença:** GPL-3.0 · **Estrelas:** 145k · **Último push:** 03/11/2026 · **Situação:** Ativo

> **Atenção:** Pede GPU. No Mac roda, mas devagar. Licença GPL.

### Doop

`App` · **testado pelo PW** · [kgoedecke/doop](https://github.com/kgoedecke/doop)

Canvas de design em que pessoas e agentes de IA desenham juntos, ao vivo. O Claude Code entra pelo MCP e as telas são HTML de verdade.

**Alternativa a:** Paper.design e Claude Design

**Para que serve:**
- Protótipo de tela feito com o agente, com outras pessoas comentando no mesmo canvas
- Fluxo clicável para validar uma ideia antes de desenvolver
- Guardar as regras de estilo de um design system para todo agente seguir

**Como começar:** `git clone https://github.com/kgoedecke/doop`, depois `docker compose up -d` na pasta e abra http://localhost:4400.

**Nível:** Avançado · **Precisa de:** Docker ou servidor · **Licença:** AGPL-3.0 · **Estrelas:** 1,7k · **Último push:** 04/11/2026 · **Situação:** Ativo

> **Atenção:** Projeto novo (ago/2026) e AGPL. Faz quase o mesmo que o Design do Claude: vale se você precisa de um canvas hospedado por você ou de um agente que não seja o Claude.

### Excalidraw MCP

`MCP` · [excalidraw/excalidraw-mcp](https://github.com/excalidraw/excalidraw-mcp)

Conector oficial do Excalidraw: o Claude desenha diagramas e fluxos à mão livre ao vivo, e você continua editando no mesmo quadro.

**Para que serve:**
- Pedir um fluxograma ou arquitetura e ajustar à mão depois
- Rascunhar uma tela ou um processo numa conversa
- Explicar uma ideia com desenho em vez de texto

**Como começar:** No Claude, adicione um conector personalizado com o endereço `https://mcp.excalidraw.com`.

**Nível:** Fácil · **Precisa de:** Instalar e usar · **Licença:** Sem licença · **Estrelas:** 5,7k · **Último push:** 24/03/2026 · **Situação:** Ativo

> **Atenção:** O repositório não declara licença. Funciona em apps que aceitam MCP Apps (Claude, ChatGPT, VS Code).

### FigCraft

`App` · [storytold/figcraft](https://github.com/storytold/figcraft)

Editor de design no estilo do Figma, aberto e nativo: componentes, auto layout, variáveis, protótipo e modo dev. Abre arquivos .fig, e o agente controla tudo por MCP, com mais de 400 comandos.

**Alternativa a:** Figma

**Para que serve:**
- Abrir um arquivo do Figma no computador, sem nuvem, e pedir para o agente mexer
- Montar um design system com componentes e variáveis pelo Claude
- Exportar tela em PNG, SVG, PDF ou código React

**Como começar:** Baixe o instalador para o seu sistema na página de Releases do repositório.

**Nível:** Fácil · **Precisa de:** Instalar e usar · **Licença:** Apache-2.0 · **Estrelas:** 4,7k · **Último push:** 07/11/2026 · **Situação:** Alpha

> **Atenção:** Em alpha: o próprio projeto diz que está a cerca de 49% de substituir o Figma. Abre .fig "no melhor esforço" e a colaboração ao vivo ainda é prévia.

### frontend-slides

`Skill` · [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides)

Skill que faz apresentações bonitas na web, usando o que o agente sabe de front-end.

**Para que serve:**
- Apresentação em HTML com animação, sem PowerPoint
- Deck rápido a partir de um texto ou de um roteiro

**Como começar:** Sem instrução específica. Passe o link para a sua IA (Claude Code, Codex…) e peça para ela instalar: `https://github.com/zarazhangrui/frontend-slides`

**Nível:** Médio · **Precisa de:** Claude Code · **Licença:** MIT · **Estrelas:** 32k · **Último push:** 23/06/2026 · **Situação:** Ativo

> **Atenção:** Comparar com os Slides do Claude antes de adotar.

### img2threejs

`Skill` · [img2threejs/img2threejs](https://github.com/img2threejs/img2threejs)

Skill que recria em 3D, só com código (Three.js), o objeto de uma foto de referência: você manda a imagem de um produto e recebe um modelo 3D que gira, anima e roda direto no navegador.

**Para que serve:**
- Pôr o produto em 3D no topo de uma landing page, sem modelar no Blender
- Criar um elemento interativo que a pessoa gira com o mouse ou o dedo
- Montar uma vitrine 3D leve, sem arquivo de modelo para baixar

**Como começar:** No terminal: `npx --yes img2threejs@latest install` e confira com `npx --yes img2threejs@latest doctor`. Depois, mande a foto do objeto para o agente e peça a recriação em Three.js.

**Nível:** Avançado · **Precisa de:** Claude Code, Terminal, Programar · **Licença:** Apache-2.0 · **Estrelas:** 22k · **Último push:** 25/11/2026 · **Situação:** Ativo

> **Atenção:** Precisa de Node 18+ e Python 3.10+. O instalador liga a skill em todos os agentes que achar no computador. O resultado é uma recriação aproximada, não um modelo fiel ao produto.

### Penpot

`App` · [penpot/penpot](https://github.com/penpot/penpot)

Plataforma de design aberta e madura, alternativa ao Figma: roda no navegador ou no seu servidor, trabalha com SVG, CSS e HTML e tem servidor MCP para o agente.

**Alternativa a:** Figma

**Para que serve:**
- Design de telas com colaboração, hospedado por você
- Ligar design e código pelo MCP, com tokens de design
- Alternativa mais madura ao FigCraft quando você precisa de um Figma aberto

**Como começar:** Crie uma conta grátis em penpot.app. Para hospedar, siga o guia de self-host com Docker.

**Nível:** Avançado · **Precisa de:** Navegador, Docker ou servidor · **Licença:** MPL-2.0 · **Estrelas:** 63k · **Último push:** 18/11/2026 · **Situação:** Ativo

> **Atenção:** Projeto de 10 anos, bem mais estável que o FigCraft. Ainda assim é design vetorial, não HTML como o Doop.

### Presenton

`App` · [presenton/presenton](https://github.com/presenton/presenton)

Gera apresentações com IA a partir de um tema ou documento, com API. Alternativa aberta ao Gamma.

**Alternativa a:** Gamma, Canva e Beautiful.ai

**Para que serve:**
- Primeiro rascunho de apresentação em minutos
- Deck gerado por API a partir de dados, como um relatório semanal
- Comparar antes com os Slides que o Claude já faz

**Como começar:** Teste em presenton.ai ou hospede com Docker seguindo o README.

**Nível:** Avançado · **Precisa de:** Docker ou servidor · **Licença:** Apache-2.0 · **Estrelas:** 12k · **Último push:** 02/11/2026 · **Situação:** Ativo

### Fooocus

`App` · [lllyasviel/Fooocus](https://github.com/lllyasviel/Fooocus)

Gera imagens com IA de um jeito simples: escreve o pedido e pronto.

**Alternativa a:** Midjourney

**Para que serve:**
- Mesmo uso do ComfyUI, para quem quer só digitar e gerar

**Como começar:** Sem instrução específica. Passe o link para a sua IA (Claude Code, Codex…) e peça para ela instalar: `https://github.com/lllyasviel/Fooocus` Precisa de placa de vídeo forte.

**Nível:** Avançado · **Precisa de:** Terminal, GPU · **Licença:** GPL-3.0 · **Estrelas:** 54k · **Último push:** 01/12/2025 · **Situação:** Parado

> **Atenção:** Sem atualização desde dez/2025. Preferir o ComfyUI.

### sand3d

`Biblioteca` · [Sandflow-ai/sand3d](https://github.com/Sandflow-ai/sand3d)

Modelagem 3D em Python feita para o agente usar.

**Para que serve:**
- Peça 3D simples (ícone, objeto) gerada por descrição

**Como começar:** Sem instrução específica. Passe o link para a sua IA (Claude Code, Codex…) e peça para ela instalar: `https://github.com/Sandflow-ai/sand3d`

**Nível:** Avançado · **Precisa de:** Programar · **Licença:** Apache-2.0 · **Estrelas:** 2,1k · **Último push:** 18/11/2026 · **Situação:** Novo

> **Atenção:** Projeto de nov/2026.

### Screenshot to Code

`App` · [abi/screenshot-to-code](https://github.com/abi/screenshot-to-code)

Transforma um print, ou uma gravação de tela, em código pronto: HTML com Tailwind, React, Vue ou Bootstrap.

**Alternativa a:** v0 e Lovable (a partir de um print)

**Para que serve:**
- Print de uma tela vira protótipo editável para propor melhoria
- Gravação do fluxo de outro app vira protótipo clicável para comparar

**Como começar:** Teste em screenshottocode.com com um print sem dado sensível. Para rodar local, precisa de chave de API.

**Nível:** Médio · **Precisa de:** Terminal, Chave de API paga · **Licença:** MIT · **Estrelas:** 81k · **Último push:** 05/11/2026 · **Situação:** Ativo

> **Atenção:** Precisa de chave de API paga (Anthropic, OpenAI ou Gemini), não usa a assinatura do Claude. O Claude Code já transforma print em HTML, inclusive direto no Doop. A versão de nuvem não deve receber tela com dado sensível.


## Deixar o design feito com IA mais bonito

### Emil Kowalski Skills

`Skill` · comece por esta · [emilkowalski/skills](https://github.com/emilkowalski/skills)

19 skills de design engineering do Emil Kowalski (ex-Vercel e Linear) para animação e acabamento de interface: escolhem a curva e a duração certas, revisam animações, coordenam o que se mexe junto e testam a tela com dados extremos.

**Para que serve:**
- Dar animações com acabamento profissional a um site genérico
- Revisar e cortar animação demais, que deixa a página com cara de IA
- Testar a tela com nomes longos, listas vazias e números enormes antes de publicar

**Como começar:** No terminal: `npx skills@latest add emilkowalski/skills`. Não sabe qual usar? Peça a skill `ask-emil`, que indica a certa para o seu caso.

**Nível:** Médio · **Precisa de:** Claude Code, Terminal · **Licença:** MIT · **Estrelas:** 60k · **Último push:** 15/11/2026 · **Situação:** Ativo

> **Atenção:** O foco é animação e detalhe de interface. Para revisar o visual geral, combina com o Impeccable ou a Taste Skill.

### Frontend Design

`Skill` · comece por esta · **testado pelo PW** · [anthropics/skills · frontend-design](https://github.com/anthropics/skills/tree/main/skills/frontend-design)

Skill oficial da Anthropic que faz o agente agir como diretor de design: parte do assunto do produto, escolhe tipografia e paleta com intenção e evita as escolhas que denunciam página feita por IA.

**Para que serve:**
- Pedir uma landing page ou uma tela nova com identidade própria, não de template
- Refazer uma interface que ficou genérica
- Servir de base para as outras skills de design da lista

**Como começar:** No Claude Code: `/plugin install frontend-design@claude-plugins-official`. Depois, peça a tela ou a página dizendo o assunto e o público.

**Nível:** Médio · **Precisa de:** Claude Code · **Licença:** Apache-2.0 · **Estrelas:** 200k · **Último push:** 03/09/2026 · **Situação:** Oficial

> **Atenção:** É a base de várias skills da lista (o Impeccable nasceu dela). Para revisar com regras automáticas, combine com o Impeccable.

### GSAP Skills

`Skill` · comece por esta · [greensock/gsap-skills](https://github.com/greensock/gsap-skills)

Skills oficiais do GSAP, a biblioteca de animação usada em sites como os da Apple: ensinam o agente a usar direito animação de entrada e saída, linha do tempo e efeito que acompanha a rolagem da página.

**Para que serve:**
- Fazer elementos aparecerem, se moverem ou ficarem presos na tela conforme a pessoa rola a página
- Montar sequências de animação sem o agente inventar código errado da biblioteca
- Animar site em React, Vue, Svelte ou HTML puro

**Como começar:** No Claude Code: `/plugin marketplace add greensock/gsap-skills`. Em outros agentes: `npx skills add https://github.com/greensock/gsap-skills`.

**Nível:** Médio · **Precisa de:** Claude Code, Terminal · **Licença:** MIT · **Estrelas:** 19k · **Último push:** 29/07/2026 · **Situação:** Oficial

> **Atenção:** O GSAP ficou 100% gratuito, inclusive os plugins que eram pagos. Animação demais pesa no celular: combine com as skills do Emil Kowalski para dosar.

### Impeccable

`Skill` · comece por esta · [pbakaus/impeccable](https://impeccable.style)

Vocabulário de design para o agente: comandos para revisar (critique, audit), dar acabamento (polish, bolder, quieter) e um detector com 62 regras que pega a cara de IA antes de publicar.

**Para que serve:**
- Achar a cara de IA numa página pronta: Inter em tudo, degradê roxo, card dentro de card, contraste ruim
- Pedir ao agente uma crítica de UX ou uma passada final de acabamento com um comando só
- Rodar "npx impeccable detect" numa pasta ou num endereço, sem instalar nada

**Como começar:** Teste sem instalar: `npx impeccable detect .` na pasta do seu site. Para instalar: `npx impeccable install`.

**Nível:** Médio · **Precisa de:** Claude Code, Terminal · **Licença:** Apache-2.0 · **Estrelas:** 117k · **Último push:** 25/11/2026 · **Situação:** Ativo

> **Atenção:** Ao instalar, cria um hook que verifica toda edição de interface e baixa um programa próprio. Tem telemetria anônima, que desliga com "npx impeccable telemetry off". Mesmo espaço da Taste Skill, da Hallmark e do Unslop.

### Hallmark

`Skill` · [Nutlope/hallmark](https://github.com/Nutlope/hallmark)

Skill contra o "design com cara de IA" para o Claude Code, com regras de layout, tipografia e cor.

**Para que serve:**
- Dar acabamento de designer a páginas e telas feitas pelo agente

**Como começar:** Sem instrução específica. Passe o link para a sua IA (Claude Code, Codex…) e peça para ela instalar: `https://github.com/Nutlope/hallmark`

**Nível:** Médio · **Precisa de:** Claude Code · **Licença:** MIT · **Estrelas:** 57k · **Último push:** 11/11/2026 · **Situação:** Ativo

> **Atenção:** Mesmo espaço da Taste Skill, do Unslop e do Impeccable. Escolher um só depois de testar na mesma página.

### Logo Design Skill

`Skill` · [kaankiziltug/logo-design-skill](https://github.com/kaankiziltug/logo-design-skill)

Skill completa de design de logo: princípios, processo, desenho em SVG, ferramentas de teste e uma biblioteca de mais de 1.400 logos de referência.

**Para que serve:**
- Criar logo em vetor (SVG) para um projeto novo
- Testar o logo em tamanho pequeno, em preto e branco e em fundo escuro

**Como começar:** Sem instrução específica. Passe o link para a sua IA (Claude Code, Codex…) e peça para ela instalar: `https://github.com/kaankiziltug/logo-design-skill`

**Nível:** Médio · **Precisa de:** Claude Code · **Licença:** MIT · **Estrelas:** 7,2k · **Último push:** 13/11/2026 · **Situação:** Ativo

### no-slop-ui

`Skill` · [LeoStehlik/no-slop-ui](https://github.com/LeoStehlik/no-slop-ui)

Skill de revisão de tela interna: dashboard, formulário e tabela. Dá ao agente um checklist para achar ação escondida, tabela difícil de ler e enfeite que atrapalha a tarefa, e fecha com veredito PASS, REVISE ou ESCALATE.

**Para que serve:**
- Revisar painel ou tela de sistema antes de entregar: o que a pessoa precisa fazer aparece primeiro?
- Conferir a tela no celular, no tablet e no desktop, com estado vazio, erro e carregando
- Usar só o prompt do README, sem instalar nada

**Como começar:** Teste sem instalar: passe o SKILL.md e o prompt do README para a sua IA revisar uma tela. Para instalar: `npx skills@1.10.1 add https://github.com/LeoStehlik/no-slop-ui --skill no-slop-ui`.

**Nível:** Médio · **Precisa de:** Claude Code, Terminal · **Licença:** MIT · **Estrelas:** 233 · **Último push:** 16/12/2026 · **Situação:** Ativo

> **Atenção:** Repo pequeno e de um autor só. É só texto (regras e checklist), sem hook nem programa. Para landing page, use a Taste Skill ou o Impeccable; este é para tela de trabalho.

### Photo Flipbook

`Skill` · [HaichaoLihc/create-photo-flipbook-ui](https://github.com/HaichaoLihc/create-photo-flipbook-ui)

Skill que transforma uma pasta de fotos num livro de fotos 3D interativo, com páginas que viram, entregue como site.

**Para que serve:**
- Álbum de viagem, casamento ou aniversário como site para presentear
- Base para um serviço de fotolivro digital
- Templates extras de galeria: anel de fotos, estante e atlas por ano

**Como começar:** No Codex, instale pelo instalador de skills com o comando do README e peça para transformar uma pasta de fotos em livro.

**Nível:** Médio · **Precisa de:** Codex, Chave de API paga · **Licença:** MIT · **Estrelas:** 657 · **Último push:** 20/10/2026 · **Situação:** Ativo

> **Atenção:** Feita para o Codex: gera a arte das páginas com o gerador de imagens da OpenAI. No Claude Code essa parte precisa de outro caminho; o livro 3D funciona igual.

### scroll-craft

`Skill` · [nateherkai/scroll-craft](https://github.com/nateherkai/scroll-craft)

Skill para sites imersivos que contam a história pela rolagem, com padrão de design e checagem de contraste e de celular.

**Para que serve:**
- Landing page de lançamento ou portfólio que prende quem rola
- Estudar os dez sites aprovados que vêm como exemplo

**Como começar:** Sem instrução específica. Passe o link para a sua IA (Claude Code, Codex…) e peça para ela instalar: `https://github.com/nateherkai/scroll-craft`

**Nível:** Médio · **Precisa de:** Claude Code · **Licença:** MIT · **Estrelas:** 4,7k · **Último push:** 30/09/2026 · **Situação:** Ativo

### Scrolltide AI Studio

`Skill` · [scrolltide/ai-studio-skill](https://github.com/scrolltide/ai-studio-skill)

Skill que faz o Claude criar sites que se mexem quando você rola, partindo do código completo de 9 sites reais da Scrolltide: filme comandado pela rolagem, camadas em paralaxe e caminhos que se desenham. No fim, tira prints da rolagem no computador e no celular e corrige o que achar.

**Alternativa a:** Templates pagos de site animado

**Para que serve:**
- Fazer a landing page de um produto com um momento marcante na rolagem
- Deixar um portfólio com menos cara de template
- Gerar um prompt pronto para Lovable, Bolt, v0 ou Cursor

**Como começar:** No Claude Code: `/plugin marketplace add scrolltide/ai-studio-skill` e `/plugin install ai-studio@scrolltide`; para os prints, no projeto, `npm i -D playwright && npx playwright install chromium`.

**Nível:** Fácil · **Precisa de:** Claude Code ou claude.ai, Node.js (para os prints) · **Licença:** MIT + uso restrito · **Estrelas:** 1,4k · **Último push:** 03/12/2026 · **Situação:** Novo

> **Atenção:** Licença mista: as instruções da skill são MIT; os 9 sites de base são da Scrolltide e podem ser usados em sites seus e de clientes, inclusive pagos, mas não revendidos como template. É a porta de entrada da Scrolltide, que vende mais modelos.

### Taste Skill

`Skill` · [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)

Faz o papel de diretor de arte do agente: define uma direção visual, busca fotos reais em acervos abertos e confere o resultado em screenshot no navegador.

**Para que serve:**
- Landing page, post do LinkedIn e página com cara menos "feita por IA"
- Revisão visual por screenshot antes de entregar um artefato

**Como começar:** No Claude Code: `/plugin marketplace add Leonxlnx/taste-skill` e `/plugin install taste-skill@taste-skill`.

**Nível:** Médio · **Precisa de:** Claude Code · **Licença:** MIT · **Estrelas:** 110k · **Último push:** 04/11/2026 · **Situação:** Ativo

> **Atenção:** Ocupa o mesmo espaço do Hallmark, do Unslop e do Impeccable. Teste na mesma página antes de escolher um.

### UI Skills

`Skill` · [ibelick/ui-skills](https://github.com/ibelick/ui-skills)

Catálogo de skills para quem faz interface (motion, tipografia, layout), com buscador pelo terminal e por MCP.

**Para que serve:**
- Achar uma skill pronta para um problema de interface específico
- Ler o playbook, que resume as lições das melhores skills de design

**Como começar:** No terminal: `npx ui-skills start` para navegar pelas skills e pegar a que precisa.

**Nível:** Médio · **Precisa de:** Claude Code · **Licença:** MIT · **Estrelas:** 10,8k · **Último push:** 07/11/2026 · **Situação:** Ativo

> **Atenção:** O MCP aponta para o site deles (ui-skills.com), que é um serviço de terceiro.

### UI UX Pro Max

`Skill` · [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)

Catálogo de design com buscador, que o agente consulta enquanto desenha: estilos, paletas, fontes, regras de UX e um checklist de entrega.

**Para que serve:**
- Checklist de UX e acessibilidade antes de entregar uma tela ou protótipo
- Regras de texto que quebra e rótulo curto, problema comum em formulário
- Cobre 22 stacks, de React e Angular a SwiftUI e Flutter

**Como começar:** No Claude Code: `/plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill` e `/plugin install ui-ux-pro-max@ui-ux-pro-max-skill`.

**Nível:** Médio · **Precisa de:** Claude Code · **Licença:** MIT · **Estrelas:** 145k · **Último push:** 04/11/2026 · **Situação:** Ativo

> **Atenção:** Quando o projeto já tem um padrão visual, usar só as regras de UX dele, não a paleta e as fontes.

### Unslop

`Skill` · [heydamir/unslop](https://github.com/heydamir/unslop)

Skill que transforma uma interface com cara de feita por IA numa interface desenhada.

**Para que serve:**
- Revisar uma tela pronta e tirar os vícios visuais de IA

**Como começar:** Sem instrução específica. Passe o link para a sua IA (Claude Code, Codex…) e peça para ela instalar: `https://github.com/heydamir/unslop`

**Nível:** Médio · **Precisa de:** Claude Code · **Licença:** CC-BY-4.0 · **Estrelas:** 18k · **Último push:** 15/11/2026 · **Situação:** Ativo

> **Atenção:** Licença CC BY 4.0: pode usar, mas precisa dar crédito. Mesmo espaço do Hallmark e da Taste Skill.


## Organizar o dia a dia

### anarlog

`App` · comece por esta · [fastrepl/anarlog](https://github.com/fastrepl/anarlog)

Anotador de reuniões no estilo do Granola, que roda no computador: escuta o áudio do Mac, transcreve localmente e monta as notas, sem bot entrando na chamada.

**Alternativa a:** Granola e Otter

**Para que serve:**
- Notas e resumo de reunião sem mandar a conversa para a nuvem
- Ata pronta logo depois da chamada

**Como começar:** Baixe o app em anarlog.so e dê permissão de microfone e áudio do sistema.

**Nível:** Fácil · **Precisa de:** Instalar e usar · **Licença:** MIT · **Estrelas:** 9,9k · **Último push:** 18/11/2026 · **Situação:** Ativo

> **Atenção:** A equipe agora toca um produto pago (char.com); o anarlog segue aberto e mantido, mas vale acompanhar.

### GenOffice

`App` · comece por esta · [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice)

Pacote de escritório aberto, alternativa ao Microsoft Office: abre e salva Word, Excel, PowerPoint e PDF de verdade, com um agente de IA embutido que edita os arquivos para você.

**Alternativa a:** Microsoft Office com Copilot

**Para que serve:**
- Pedir para a IA montar ou revisar uma planilha, um documento ou uma apresentação no formato original
- Editar e converter arquivos do Office sem pagar licença
- Deixar o Claude Code ou o Codex mexer em arquivos do Office pela skill que vem junto

**Como começar:** Baixe o instalador para Mac, Windows ou Linux na página de releases e configure o modelo de IA na primeira abertura.

**Nível:** Fácil · **Precisa de:** Instalar e usar, Chave de API paga · **Licença:** Apache-2.0 · **Estrelas:** 13,3k · **Último push:** 03/12/2026 · **Situação:** Novo

> **Atenção:** Os arquivos ficam no seu computador; só as chamadas de IA saem, para o provedor que você escolher (sua chave do Claude, OpenAI, Gemini ou um modelo local). O login da Genspark é opcional.

### Postiz

`App` · comece por esta · [gitroomhq/postiz-app](https://github.com/gitroomhq/postiz-app)

Agenda e publica posts em várias redes (Instagram, LinkedIn, TikTok, YouTube e outras), com um agente de IA que ajuda a criar e programar.

**Alternativa a:** Buffer, Hootsuite e mLabs

**Para que serve:**
- Programar a semana inteira de posts de uma vez
- Pedir ao Claude para agendar as peças prontas nos dias certos
- Ver num calendário só o que sai em cada rede

**Como começar:** Teste na nuvem em postiz.com ou hospede com Docker seguindo o README.

**Nível:** Avançado · **Precisa de:** Docker ou servidor · **Licença:** AGPL-3.0 · **Estrelas:** 42k · **Último push:** 18/11/2026 · **Situação:** Ativo

> **Atenção:** AGPL. Tem versão de nuvem paga; a versão que você mesmo hospeda é grátis.

### Yogurt

`App` · comece por esta · [FrigadeHQ/yogurt](https://github.com/FrigadeHQ/yogurt)

Anotações de reunião que ficam no computador: grava o microfone e o áudio da chamada, transcreve, resume e responde perguntas sobre as reuniões, sem bot entrando na chamada.

**Alternativa a:** Granola, Otter e Fireflies

**Para que serve:**
- Ata e resumo de reunião do Zoom, Teams ou Meet sem nuvem
- Perguntar "o que ficou combinado sobre X?" e receber a resposta com o trecho da reunião
- Exportar notas e transcrição em Markdown

**Como começar:** Baixe em yogurt.so ou, no Mac: `brew install --cask frigadehq/yogurt/yogurt`.

**Nível:** Fácil · **Precisa de:** Instalar e usar · **Licença:** MIT · **Estrelas:** 3,4k · **Último push:** 25/11/2026 · **Situação:** Novo

> **Atenção:** Tem instalador para Mac e é mais simples de começar que o anarlog, que faz o mesmo. Projeto de nov/2026. Avisar quem está na chamada que ela está sendo gravada.

### AI File Sorter

`App` · [hyperfield/ai-file-sorter](https://github.com/hyperfield/ai-file-sorter)

Organiza pastas bagunçadas com IA: sugere uma categoria e um nome melhor para cada arquivo (fotos, documentos, áudio e vídeo) e só mexe depois que você aprova.

**Alternativa a:** Hazel (Mac)

**Para que serve:**
- Arrumar a pasta de Downloads e o HD externo de uma vez
- Renomear fotos como IMG_2048.jpg para nomes que dizem o que tem nelas

**Como começar:** Baixe o app em filesorter.app, aponte para a pasta de Downloads e revise as sugestões antes de aplicar.

**Nível:** Fácil · **Precisa de:** Instalar e usar · **Licença:** AGPL-3.0 · **Estrelas:** 1,9k · **Último push:** 21/11/2026 · **Situação:** Ativo

> **Atenção:** Roda com modelo local, sem mandar nada para fora. Se você ligar o nome do lugar nas fotos, as coordenadas vão para o OpenStreetMap.

### claude-hud

`Plugin` · [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud)

Plugin do Claude Code que mostra o que está acontecendo: uso de contexto, ferramentas ativas, agentes rodando e progresso das tarefas.

**Para que serve:**
- Ver quanto do contexto já foi usado antes de a conversa ficar longa
- Acompanhar subagentes e tarefas em andamento

**Como começar:** Sem instrução específica. Passe o link para a sua IA (Claude Code, Codex…) e peça para ela instalar: `https://github.com/jarrodwatts/claude-hud`

**Nível:** Médio · **Precisa de:** Claude Code · **Licença:** MIT · **Estrelas:** 29k · **Último push:** 10/11/2026 · **Situação:** Ativo

### Open SEO

`App` · [every-app/open-seo](https://github.com/every-app/open-seo)

Ferramenta de SEO aberta: pesquisa de palavra-chave, análise de concorrente e de links, pagando só pelas consultas que fizer, sem assinatura.

**Alternativa a:** Semrush e Ahrefs

**Para que serve:**
- Descobrir por quais palavras o seu site ou o do concorrente aparece no Google
- Planejar conteúdo com base em busca real
- Deixar o agente fazer a análise de SEO pelas skills prontas

**Como começar:** Sem instrução específica. Passe o link para a sua IA (Claude Code, Codex…) e peça para ela instalar: `https://github.com/every-app/open-seo`

**Nível:** Avançado · **Precisa de:** Chave de API paga, Docker ou servidor · **Licença:** MIT · **Estrelas:** 29k · **Último push:** 30/11/2026 · **Situação:** Ativo

> **Atenção:** Os dados vêm da DataForSEO, paga por consulta (chave sua). Hospedado por você roda na Cloudflare no plano de US$ 5/mês; a versão pronta deles custa US$ 10/mês.

### PasteGuard

`App` · [sgasser/pasteguard](https://github.com/sgasser/pasteguard)

Filtro de privacidade que fica entre você e a IA: troca nomes, e-mails, documentos e senhas por marcadores antes de o texto sair do computador, e devolve os dados reais na resposta.

**Para que serve:**
- Colar texto com dados de cliente no ChatGPT ou no Claude sem expor ninguém
- Proteger o que agentes de código mandam para a API
- Atender regra de LGPD ao usar IA no trabalho

**Como começar:** No terminal: `docker run --rm -p 3000:3000 ghcr.io/sgasser/pasteguard:latest` e aponte o app ou agente para `http://localhost:3000` no lugar do endereço da IA.

**Nível:** Avançado · **Precisa de:** Docker ou servidor · **Licença:** Apache-2.0 · **Estrelas:** 847 · **Último push:** 30/11/2026 · **Situação:** Novo

> **Atenção:** A extensão de navegador (ChatGPT, Claude, Gemini) ainda é experimental. Projeto pequeno: teste com dados falsos antes de confiar.

### airhand

`App` · [sqlpxc/airhand](https://github.com/sqlpxc/airhand)

Acesso remoto ao computador com baixa latência, até 120 quadros por segundo, em Windows, Mac, Linux, Android e navegador.

**Alternativa a:** TeamViewer, AnyDesk e Parsec

**Para que serve:**
- Usar o Mac de outro lugar com fluidez

**Como começar:** Baixe o app para os dois computadores na página de Releases do repositório.

**Nível:** Fácil · **Precisa de:** Instalar e usar · **Licença:** MIT · **Estrelas:** 1,4k · **Último push:** 18/11/2026 · **Situação:** Novo

> **Atenção:** Projeto de out/2026. Acesso remoto exige cuidado com segurança.

### BookOrbit

`App` · [bookorbit/bookorbit](https://github.com/bookorbit/bookorbit)

Biblioteca própria para ebooks, PDFs, audiolivros e quadrinhos, que roda no seu servidor e tem app para iPhone e Apple Watch.

**Alternativa a:** Kindle e Audible (para os arquivos que você já tem)

**Para que serve:**
- Juntar todos os seus livros e audiolivros num lugar só
- Ler e ouvir o mesmo livro sincronizado
- Levar a biblioteca para o celular e ler sem internet

**Como começar:** Abra a demonstração indicada no README para conhecer; para instalar, siga o passo a passo com Docker.

**Nível:** Avançado · **Precisa de:** Docker ou servidor · **Licença:** AGPL-3.0 · **Estrelas:** 6,9k · **Último push:** 02/12/2026 · **Situação:** Ativo

> **Atenção:** Serve para os arquivos que você já tem, não vende nem empresta livros. Tem uma demonstração online para testar antes de instalar.

### crawlseo

`App` · [crawlseo/crawlseo](https://github.com/crawlseo/crawlseo)

Painel de SEO gratuito que roda no seu servidor: junta Google Search Console, varredura do site e Core Web Vitals, e tem MCP para o agente consultar os dados.

**Alternativa a:** Ahrefs e Semrush

**Para que serve:**
- Acompanhar como o seu site aparece no Google sem pagar ferramenta
- Achar páginas com erro, lentas ou fora do índice
- Perguntar ao Claude sobre o SEO do site usando os seus dados

**Como começar:** Siga o README: copie o `.env.example`, coloque as credenciais do Google e suba com Docker Compose.

**Nível:** Avançado · **Precisa de:** Docker ou servidor · **Licença:** MIT · **Estrelas:** 724 · **Último push:** 22/11/2026 · **Situação:** Ativo

> **Atenção:** Você precisa criar credenciais do Google (OAuth) para ligar o Search Console. O MCP só lê, não muda nada. Pesquisa de palavras e backlinks usa a DataForSEO, que é paga e opcional.

### NetWatch

`Terminal` · [matthart1983/netwatch](https://github.com/matthart1983/netwatch)

Diagnóstico de rede no terminal: mostra o tráfego ao vivo, cada conexão aberta com o programa por trás dela e a latência de cada salto até o destino.

**Alternativa a:** Little Snitch (só para ver, sem bloquear) e Wireshark

**Para que serve:**
- Descobrir qual programa está usando a internet ou deixando tudo lento
- Ver para onde o computador está se conectando
- Investigar queda e lentidão de rede sem instalar nada pesado

**Como começar:** `brew install netwatch` e rode `netwatch` no terminal.

**Nível:** Médio · **Precisa de:** Terminal · **Licença:** MIT · **Estrelas:** 3,9k · **Último push:** 03/12/2026 · **Situação:** Ativo

> **Atenção:** Para ver o conteúdo dos pacotes, pede permissão de captura (administrador). Sem ela, mostra conexões e tráfego.

### Plane

`App` · [makeplane/plane](https://github.com/makeplane/plane)

Gestão de projetos aberta, alternativa ao Jira, Linear e ClickUp: tarefas, sprints, documentos e triagem.

**Alternativa a:** Jira, Linear, Monday e ClickUp

**Para que serve:**
- Organizar um projeto pessoal com quadro, ciclos e documentos
- Hospedar para um time pequeno sem pagar por usuário

**Como começar:** Teste na nuvem em plane.so ou hospede com Docker seguindo o README.

**Nível:** Avançado · **Precisa de:** Docker ou servidor · **Licença:** AGPL-3.0 · **Estrelas:** 63k · **Último push:** 17/11/2026 · **Situação:** Ativo

> **Atenção:** AGPL. Para projeto pessoal, um quadro simples pode bastar.

### Taskosaur

`App` · [Taskosaur/Taskosaur](https://github.com/Taskosaur/Taskosaur)

Gestão de projetos com IA na conversa: você pede em texto e ela cria, organiza e executa as tarefas, além do quadro, sprints e relatórios de sempre.

**Alternativa a:** Jira e Asana

**Para que serve:**
- Criar e distribuir tarefas pedindo em linguagem natural
- Ter quadro kanban e sprints no seu servidor
- Testar gestão de projetos com IA sem pagar por usuário

**Como começar:** No terminal: clone o repositório, `cp .env.example .env` e `docker compose -f docker-compose.dev.yml up`. A chave de IA entra nas configurações do app.

**Nível:** Avançado · **Precisa de:** Docker ou servidor, Chave de API paga · **Licença:** Licença própria · **Estrelas:** 635 · **Último push:** 01/12/2026 · **Situação:** Novo

> **Atenção:** Licença BSL: uso próprio liberado, mas não pode virar serviço concorrente. Projeto pequeno; para algo mais maduro, veja o Plane.

### Windrecorder

`App` · [yuka-friends/Windrecorder](https://github.com/yuka-friends/Windrecorder)

Grava tudo o que passa na tela, em arquivo pequeno, e deixa buscar depois pelo texto que apareceu ou pela descrição da imagem.

**Alternativa a:** Windows Recall e Rewind

**Para que serve:**
- Achar aquela tela que você viu na semana passada e não salvou

**Como começar:** Só no Windows: siga a instalação do README (precisa do ffmpeg).

**Nível:** Fácil · **Precisa de:** Instalar e usar, Só Windows · **Licença:** GPL-2.0 · **Estrelas:** 4k · **Último push:** 25/09/2026 · **Situação:** Só Windows

> **Atenção:** Só funciona no Windows. E guarda tudo o que aparece na tela, inclusive senha e dado sensível.


## Finanças, viagem e currículo

### ezBookkeeping

`App` · [mayswind/ezbookkeeping](https://github.com/mayswind/ezbookkeeping)

App de finanças pessoais que roda no seu próprio computador ou servidor: lançamentos, contas, categorias e gráficos, com versão para celular e leitura de comprovante por IA.

**Alternativa a:** Mobills e Organizze

**Para que serve:**
- Controlar gastos sem entregar seus dados bancários a um app de terceiros
- Importar o extrato do banco em OFX ou CSV em vez de digitar tudo
- Lançar um gasto tirando foto do comprovante

**Como começar:** Teste na demo aberta (ezbookkeeping-demo.mayswind.net). Para instalar: `docker run -p8080:8080 mayswind/ezbookkeeping` e abra http://localhost:8080. Em português do Brasil.

**Nível:** Avançado · **Precisa de:** Docker ou servidor · **Licença:** MIT · **Estrelas:** 6,2k · **Último push:** 01/12/2026 · **Situação:** Ativo

> **Atenção:** Cada pessoa tem o seu login e os seus dados: não tem conta compartilhada de casal ou família (o pedido está aberto no repositório). Não importa fatura em PDF. Para não perder dados, rode com volume persistente.

### Reactive Resume

`App` · [reactive-resume/reactive-resume](https://github.com/reactive-resume/reactive-resume)

Criador de currículo aberto e gratuito: você escreve e vê a página pronta ao lado, baixa em PDF, Word ou Markdown, ou compartilha por link.

**Alternativa a:** Canva e Zety (currículo)

**Para que serve:**
- Manter o currículo atualizado num modelo bonito, sem pagar assinatura
- Gerar versões do currículo para vagas diferentes

**Como começar:** Crie uma conta grátis em rxresu.me e importe o currículo que você já tem.

**Nível:** Fácil · **Precisa de:** Navegador · **Licença:** MIT · **Estrelas:** 46k · **Último push:** 20/11/2026 · **Situação:** Ativo

> **Atenção:** Grátis no site deles ou hospedado por você. A IA é opcional e usa um provedor que você conecta.

### Sure

`App` · [we-promise/sure](https://github.com/we-promise/sure)

App de finanças pessoais que você mesmo hospeda: contas, gastos, orçamento e patrimônio num lugar só. É a continuação, feita pela comunidade, do Maybe Finance.

**Alternativa a:** Mobills, Organizze e YNAB

**Para que serve:**
- Controlar gastos e patrimônio sem entregar os dados a um app de terceiro
- Consultar as suas finanças por um agente de IA, que tem acesso próprio ao app

**Como começar:** Hospede com Docker seguindo o guia de hosting do repositório (docs/hosting/docker.md).

**Nível:** Avançado · **Precisa de:** Docker ou servidor · **Licença:** AGPL-3.0 · **Estrelas:** 17,9k · **Último push:** 25/11/2026 · **Situação:** Ativo

> **Atenção:** AGPL. A conexão automática com banco foi pensada para fora do Brasil: confira como importar extrato de banco brasileiro antes de adotar.

### TaxHacker

`App` · [vas3k/TaxHacker](https://github.com/vas3k/TaxHacker)

Contabilidade com IA que você mesmo hospeda: tira foto do recibo ou sobe a nota em PDF, e ele extrai valor, data, loja, itens e impostos e lança como despesa ou receita.

**Alternativa a:** Expensify

**Para que serve:**
- Controlar as despesas de um projeto pessoal ou de PJ sem digitar nota por nota
- Separar os gastos por projeto e categoria e exportar para o contador

**Como começar:** Teste em taxhacker.app ou hospede com Docker seguindo o README.

**Nível:** Avançado · **Precisa de:** Docker ou servidor, Chave de API paga · **Licença:** MIT · **Estrelas:** 6,9k · **Último push:** 20/11/2026 · **Situação:** Ativo

> **Atenção:** Ainda em desenvolvimento inicial, nas palavras do autor. Usa OpenAI, Gemini ou Mistral, que são pagos, ou um modelo local.

### TREK

`App` · [liketrek/TREK](https://github.com/liketrek/TREK)

Planejador de viagem completo, hospedado por você: roteiro no mapa editado em tempo real por quem vai junto, reservas, custos divididos, lista de mala e diário da viagem.

**Alternativa a:** Wanderlog e TripIt

**Para que serve:**
- Montar uma viagem em família ou com amigos, todo mundo editando junto
- Dividir os gastos e guardar as reservas num lugar só

**Como começar:** Teste a demonstração em demo.liketrek.com e, se gostar, hospede com Docker seguindo o README.

**Nível:** Avançado · **Precisa de:** Docker ou servidor · **Licença:** AGPL-3.0 · **Estrelas:** 15,9k · **Último push:** 25/11/2026 · **Situação:** Ativo

> **Atenção:** AGPL. Tem servidor MCP, então o Claude pode montar o roteiro dentro do app.


## Agentes e automação

### Agent Browser

`Terminal` · comece por esta · [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser)

Navegador feito para agentes de IA, da Vercel: o agente abre sites, lê a página como uma lista de elementos e clica, preenche e navega por você.

**Para que serve:**
- Deixar o agente testar o seu site ou app clicando de verdade
- Automatizar tarefas repetitivas em sites que não têm API
- Conferir um fluxo (cadastro, compra) depois de cada mudança

**Como começar:** No terminal: `npm install -g agent-browser` e depois `agent-browser install`, que baixa o navegador.

**Nível:** Médio · **Precisa de:** Terminal · **Licença:** Apache-2.0 · **Estrelas:** 55k · **Último push:** 01/12/2026 · **Situação:** Ativo

> **Atenção:** Ele age em sites reais: não deixe o agente entrar logado em conta de banco ou de trabalho sem acompanhar.

### Claude Code Safety Net

`Plugin` · comece por esta · [kenryu42/cc-safety-net](https://github.com/kenryu42/cc-safety-net)

Trava de segurança que roda antes de cada comando do agente e bloqueia o que é destrutivo, como apagar pastas, desfazer trabalho no Git ou ler arquivos de senha.

**Para que serve:**
- Deixar o agente trabalhar mais solto sem medo de um "rm -rf" errado
- Proteger arquivos de credencial (.env, chaves) da leitura do agente
- Ter a mesma proteção no Claude Code, Codex, Cursor e outros

**Como começar:** No terminal: `npx -y cc-safety-net@latest install` e confira com `npx -y cc-safety-net@latest doctor`.

**Nível:** Médio · **Precisa de:** Claude Code, Terminal · **Licença:** MIT · **Estrelas:** 2,1k · **Último push:** 01/12/2026 · **Situação:** Ativo

> **Atenção:** Precisa de Node 22+. É uma rede de proteção, não substitui backup nem revisar o que o agente faz.

### Plannotator

`Plugin` · comece por esta · [backnotprop/plannotator](https://github.com/backnotprop/plannotator)

Abre no navegador o plano, o documento ou o código que o agente fez, para você marcar trechos, comentar e mandar o retorno de volta para ele.

**Para que serve:**
- Revisar o plano do Claude Code antes de ele sair programando
- Comentar linha a linha as mudanças de código, como numa revisão de PR
- Acompanhar vários agentes trabalhando sem perder decisão importante

**Como começar:** No Claude Code: `/plugin marketplace add backnotprop/plannotator` e instale o plugin `plannotator`. Depois é só pedir um plano ao agente.

**Nível:** Médio · **Precisa de:** Claude Code, Terminal · **Licença:** Apache-2.0 · **Estrelas:** 16k · **Último push:** 01/12/2026 · **Situação:** Ativo

> **Atenção:** Funciona também com Codex, Copilot CLI, Gemini CLI e outros. Roda local no navegador; o recurso de compartilhar gera link com o conteúdo, então cuidado ao compartilhar código da empresa.

### Agent Orchestrator

`App` · [OrchestratorInc/agent-orchestrator](https://github.com/OrchestratorInc/agent-orchestrator)

App de desktop que coloca vários agentes de código trabalhando ao mesmo tempo: um agente principal divide a tarefa, cada parte roda numa cópia isolada do projeto e tudo aparece num quadro kanban com PR, testes e revisão.

**Para que serve:**
- Pôr Claude Code, Codex e outros agentes para tocar várias tarefas em paralelo
- Ver num quadro só o que está esperando você: PR, teste quebrado ou revisão
- Acompanhar e responder os agentes pelo celular

**Como começar:** Baixe o app para Mac, Windows ou Linux em orchestrator.inc/download e abra a pasta do seu projeto.

**Nível:** Médio · **Precisa de:** Instalar e usar, Claude Code · **Licença:** Apache-2.0 · **Estrelas:** 15k · **Último push:** 02/12/2026 · **Situação:** Ativo

> **Atenção:** Pede login numa conta da Orchestrator para ligar o desktop ao celular. Vários agentes em paralelo gastam o limite do seu plano bem mais rápido.

### CLI-Anything

`Terminal` · [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)

Transforma programas comuns, como editores de imagem, de áudio e de documento, em comandos de terminal que um agente de IA consegue usar sozinho.

**Para que serve:**
- Deixar o agente operar um programa que não tem integração com IA
- Instalar de uma vez comandos prontos feitos pela comunidade para dezenas de programas
- Automatizar tarefas repetidas em programas de desktop

**Como começar:** No terminal: `pip install cli-anything-hub` e depois `cli-hub install <programa>`. A lista está em hkuds.github.io/CLI-Anything.

**Nível:** Avançado · **Precisa de:** Terminal, Programar · **Licença:** Apache-2.0 · **Estrelas:** 69k · **Último push:** 20/11/2026 · **Situação:** Ativo

> **Atenção:** É mais útil para quem já mexe com terminal. Os comandos da comunidade são feitos por terceiros: confira o que cada um faz antes de instalar.

### Deskcomm CRM

`App` · [melgarafael/DeskcommCRM](https://github.com/melgarafael/DeskcommCRM)

CRM brasileiro com agentes de IA que atendem e vendem pelo WhatsApp, rodando no seu próprio servidor, com instalador em português passo a passo.

**Alternativa a:** Kommo, Octadesk e Intercom

**Para que serve:**
- Atender e qualificar clientes no WhatsApp com um agente de IA
- Organizar o funil de vendas de quem vende por conversa
- Ter um CRM com dados no seu servidor, pensando em LGPD

**Como começar:** Na sua VPS: `git clone https://github.com/melgarafael/DeskcommCRM.git`, `cd DeskcommCRM` e `bash hostgator-setup-kit/install.sh`. O instalador pergunta o resto.

**Nível:** Avançado · **Precisa de:** Docker ou servidor, Chave de API paga · **Licença:** MIT · **Estrelas:** 5,6k · **Último push:** 01/12/2026 · **Situação:** Ativo

> **Atenção:** Precisa de uma VPS, conta no Supabase e chave de IA (OpenRouter, Anthropic ou OpenAI). WhatsApp por API não oficial (WAHA): risco de bloqueio do número.

### Dify

`App` · [langgenius/dify](https://github.com/langgenius/dify)

Plataforma para montar aplicações de IA arrastando blocos: agentes, fluxos e chat que responde com base nos seus documentos, com vários modelos.

**Alternativa a:** GPTs personalizados do ChatGPT e Coze

**Para que serve:**
- Criar um assistente que responde com base nos documentos da empresa
- Montar um fluxo de IA (ler, resumir, classificar) sem programar
- Testar o mesmo pedido em modelos diferentes

**Como começar:** No terminal, dentro da pasta do projeto: `cd docker`, `cp .env.example .env` e `docker compose up -d`. O README explica a chave que precisa ir no `.env` antes.

**Nível:** Avançado · **Precisa de:** Docker ou servidor, Chave de API paga · **Licença:** Licença própria · **Estrelas:** 162k · **Último push:** 01/12/2026 · **Situação:** Ativo

> **Atenção:** Licença Apache modificada: uso interno é livre, mas oferecer como serviço para vários clientes exige licença comercial, e não pode tirar a marca Dify. Pede no mínimo 2 núcleos e 4 GB de RAM.

### Emdash

`App` · [generalaction/emdash](https://github.com/generalaction/emdash)

App de computador para rodar vários agentes de código ao mesmo tempo (Claude Code, Codex e outros), cada um isolado na sua própria cópia do projeto, sem um atropelar o outro.

**Alternativa a:** vários terminais do Claude Code abertos ao mesmo tempo

**Para que serve:**
- Mandar um agente corrigir um bug enquanto outro faz uma tela nova
- Comparar a solução de dois agentes para o mesmo pedido
- Revisar o que cada agente mudou e abrir o pull request pelo app

**Como começar:** No Mac: `brew install --cask emdash`. Windows e Linux têm instalador na página de Releases.

**Nível:** Médio · **Precisa de:** Instalar e usar, Claude Code · **Licença:** Apache-2.0 · **Estrelas:** 6,3k · **Último push:** 01/12/2026 · **Situação:** Ativo

> **Atenção:** Cada agente gasta o seu próprio limite ou crédito: rodar vários em paralelo consome mais rápido.

### gstack

`Skill` · [garrytan/gstack](https://github.com/garrytan/gstack)

O setup do Claude Code do Garry Tan: 23 ferramentas que fazem papel de CEO, designer, gerente de engenharia, release, documentação e QA.

**Para que serve:**
- Estudar como ele organiza papéis e revisões com o agente
- Pegar uma ou outra skill (revisão, QA) para o seu fluxo

**Como começar:** Leia o README antes. A instalação (`git clone` em ~/.claude/skills e `./setup`) mexe no seu CLAUDE.md.

**Nível:** Médio · **Precisa de:** Claude Code · **Licença:** MIT · **Estrelas:** 142k · **Último push:** 18/11/2026 · **Situação:** Ativo

> **Atenção:** A instalação manda mexer no CLAUDE.md e proibir as ferramentas do Chrome. Leia antes e não instale inteiro se você já tem um setup próprio.

### LobeHub

`App` · [lobehub/lobehub](https://github.com/lobehub/lobehub)

Plataforma de chat e agentes com vários modelos de IA, que você mesmo hospeda.

**Alternativa a:** ChatGPT e Claude no navegador

**Para que serve:**
- Um chat de agentes prontos e compartilhados para um time
- Base de conhecimento consultável por quem não usa Claude Code

**Como começar:** Teste em lobehub.com ou hospede com Docker seguindo o README. Você conecta a chave do modelo.

**Nível:** Avançado · **Precisa de:** Docker ou servidor, Chave de API paga · **Licença:** Licença própria · **Estrelas:** 84k · **Último push:** 03/11/2026 · **Situação:** Ativo

> **Atenção:** Licença própria: confirmar as condições antes de qualquer uso comercial.

### OpenBot

`App` · [CopilotKit/OpenBot](https://github.com/CopilotKit/OpenBot)

Assistente de IA para o time que você hospeda: um "colega de trabalho" com IA que se liga às suas ferramentas, com o modelo de IA que você escolher.

**Alternativa a:** ChatGPT Enterprise

**Para que serve:**
- Ter um assistente de IA interno sem depender de um produto fechado
- Ligar a IA às ferramentas do time pelo MCP
- Começar no seu notebook e depois levar para o servidor da empresa

**Como começar:** Baixe o app para Mac ou Windows no README e configure o modelo de IA na primeira abertura.

**Nível:** Fácil · **Precisa de:** Instalar e usar, Chave de API paga · **Licença:** MIT · **Estrelas:** 14k · **Último push:** 01/12/2026 · **Situação:** Ativo

> **Atenção:** O app de Mac e Windows já vem pronto, mas roda o servidor via Docker por baixo. Precisa de chave de um modelo (OpenAI, Claude, Gemini ou um local).

### OpenWork

`App` · [different-ai/openwork](https://github.com/different-ai/openwork)

Alternativa aberta ao Claude Cowork: agentes que trabalham nos arquivos do seu computador, com skills, conectores e mais de 50 modelos à escolha.

**Alternativa a:** Claude Cowork

**Para que serve:**
- Pedir a um agente que organize, leia e escreva arquivos de uma pasta
- Usar o mesmo jeito de trabalhar do Cowork com outros modelos
- Reunir skills e conectores num lugar só

**Como começar:** Peça para a sua IA: `Install OpenWork on my computer, set up my first workspace, and open it ready to use. Follow the steps in https://openworklabs.com/start.md`

**Nível:** Fácil · **Precisa de:** Instalar e usar, Chave de API paga · **Licença:** Mista · **Estrelas:** 25k · **Último push:** 01/12/2026 · **Situação:** Ativo

> **Atenção:** Licença mista: a maior parte é aberta, mas a pasta `ee/` tem licença comercial própria. O agente mexe nos seus arquivos: comece por uma pasta de teste.

### Flowise

`App` · [FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise)

Monta agentes e fluxos de IA arrastando blocos, sem programar.

**Alternativa a:** n8n e Make (fluxos com IA)

**Para que serve:**
- Protótipo de ideia para mostrar: triagem automática de chamados, chatbot de suporte

**Como começar:** Com o Node instalado: `npx flowise start` e abra http://localhost:3000.

**Nível:** Avançado · **Precisa de:** Docker ou servidor · **Licença:** Licença própria · **Estrelas:** 56k · **Último push:** 13/08/2026 · **Situação:** Arquivado

> **Atenção:** Repositório arquivado: sem manutenção. Só para protótipo, nunca em produção.

### Laya

`Biblioteca` · [NandhaKishorM/laya](https://github.com/NandhaKishorM/laya)

Motor de decisão rápido para desenvolvedor: classifica um texto, dá nota ou responde sim ou não em mais de 100 línguas, em milissegundos, sem chamar um modelo grande.

**Para que serve:**
- Triagem automática de mensagens ou chamados (urgente, reclamação, cancelamento) a custo quase zero
- Filtro barato antes de mandar algo para um agente mais caro

**Como começar:** No terminal: `pip install laya` e siga o Quickstart do README.

**Nível:** Avançado · **Precisa de:** Programar · **Licença:** Apache-2.0 · **Estrelas:** 35k · **Último push:** 08/11/2026 · **Situação:** Ativo

> **Atenção:** Ferramenta de programador, em Python. Projeto de set/2026.

### MetaGPT

`Biblioteca` · [FoundationAgents/MetaGPT](https://github.com/FoundationAgents/MetaGPT)

Monta uma "empresa de software" feita de agentes: a partir de um requisito de uma linha, papéis de PM, arquiteto e engenheiro geram histórias, análise competitiva, PRD, APIs e código.

**Para que serve:**
- Referência de como dividir papéis e passos entre agentes
- Rascunho de PRD a partir de uma ideia

**Como começar:** Para estudar: leia o README e os exemplos. Para rodar: `pip install --upgrade metagpt` (Python abaixo do 3.12).

**Nível:** Avançado · **Precisa de:** Programar, Chave de API paga · **Licença:** MIT · **Estrelas:** 71k · **Último push:** 21/01/2026 · **Situação:** Parado

> **Atenção:** Sem atualização desde jan/2026, pede Python abaixo do 3.12 e chave de API paga. Ler as ideias, não instalar.

### OpenHands

`App` · [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands)

Agente que escreve e roda código sozinho, num ambiente isolado.

**Alternativa a:** Devin

**Para que serve:**
- Protótipo de tela ou script feito do zero, num ambiente separado
- Vale se você quer um agente hospedado por você ou com outro modelo; quem já usa o Claude Code tem quase tudo isso

**Como começar:** Sem instrução específica. Passe o link para a sua IA (Claude Code, Codex…) e peça para ela instalar: `https://github.com/OpenHands/OpenHands` Roda em Docker e pede a chave do modelo que você usa.

**Nível:** Avançado · **Precisa de:** Docker ou servidor, Chave de API paga · **Licença:** MIT · **Estrelas:** 93k · **Último push:** 03/11/2026 · **Situação:** Ativo

### Vibecraft

`App` · [Nearcyan/vibecraft](https://github.com/Nearcyan/vibecraft)

Mostra o Claude Code trabalhando como um personagem numa oficina 3D no navegador: cada ferramenta que ele usa vira uma estação (ler é a estante, escrever é a mesa).

**Para que serve:**
- Acompanhar de um jeito visual o que o agente está fazendo
- Mostrar como funciona um agente de código numa aula ou demo

**Como começar:** No terminal: `npx vibecraft setup` e depois `npx vibecraft`. Abra http://localhost:4003 e use o Claude Code normalmente.

**Nível:** Médio · **Precisa de:** Claude Code, Terminal · **Licença:** MIT · **Estrelas:** 1,5k · **Último push:** 18/01/2026 · **Situação:** Parado

> **Atenção:** Mais curiosidade que ferramenta de trabalho. Sem atualização desde jan/2026.


## Cursos, área de membros e comunidade

### Education Agent Skills

`Skill` · [GarethManning/education-agent-skills](https://github.com/GarethManning/education-agent-skills)

165 skills para professores e alunos baseadas em pesquisa sobre ensino: planejar aula, criar avaliação, dar feedback, montar slides e um modo coach de estudo para o aluno.

**Para que serve:**
- Planejar aulas e sequências didáticas com o Claude
- Criar avaliações, rubricas e feedback para alunos
- Dar ao aluno um coach de estudos separado das ferramentas do professor

**Como começar:** Instale o plugin `educator-toolkit` pelo README (professores) ou o `edu-student` (alunos).

**Nível:** Médio · **Precisa de:** Claude Code · **Licença:** CC BY-SA 4.0 · **Estrelas:** 1,1k · **Último push:** 29/11/2026 · **Situação:** Ativo

> **Atenção:** Conteúdo em inglês e com a cara do ensino de países anglófonos; adapte para a realidade brasileira. Roda na sua conta de IA, sem servidor de terceiros.

### Game-Anything

`Skill` · [HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything)

Skills para o agente de IA transformar qualquer assunto num jogo para aprender decidindo: você diz o tema numa frase, ele pergunta o que precisa, monta o jogo e confere se as regras ensinam o conteúdo certo.

**Alternativa a:** Kahoot

**Para que serve:**
- Transformar um treinamento ou onboarding em jogo
- Criar um jogo para ensinar um conceito difícil, como juros ou priorização
- Estudar um assunto novo jogando

**Como começar:** Clone o repositório, rode `npm install` e `bash scripts/install.sh <pasta-do-projeto>`; abra a pasta no Claude Code e peça "Use `ga-start` para fazer um jogo sobre ...".

**Nível:** Médio · **Precisa de:** Terminal, Node.js, Claude Code · **Licença:** MIT · **Estrelas:** 5,8k · **Último push:** 10/12/2026 · **Situação:** Novo

> **Atenção:** É do laboratório HKUDS, da Universidade de Hong Kong. A instalação baixa o Chromium para o agente testar o jogo. Quem cria o jogo é o seu agente, então gasta do seu plano.

### Icarus

`App` · [tiberiolemes/icarus-area-de-membros](https://github.com/tiberiolemes/icarus-area-de-membros)

Plataforma de código aberto para montar a sua área de membros e vender cursos online: aulas em texto, vídeo e áudio, certificados, suporte por chamados e comunidade com moderação manual.

**Alternativa a:** Hotmart Club, Kiwify e Memberkit

**Para que serve:**
- Vender e entregar um curso sem pagar mensalidade de plataforma
- Comunidade de alunos com aprovação manual de cada publicação
- Certificado com verificação pública por código

**Como começar:** Teste a demonstração pública, com acesso de aluno e de administrador: `https://tiberiolemes.github.io/icarus-area-de-membros/`. Para instalar: `npm ci`, `npm run local:start` e `npm run dev`.

**Nível:** Avançado · **Precisa de:** Docker ou servidor · **Licença:** MIT · **Estrelas:** 1 · **Último push:** 25/11/2026 · **Situação:** Novo

> **Atenção:** Projeto novo (nov/2026). Para vender de verdade, precisa configurar Supabase, e-mail, Asaas e Bunny; a cobrança fica bloqueada até essa homologação.


## Construir apps e interfaces

### Modern Web Guidance

`Skill` · comece por esta · [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance)

Skill oficial mantida pelas equipes do Chrome, Edge, Firefox e MDN que ensina o agente a usar os recursos atuais da web em vez de código antigo e pesado.

**Para que serve:**
- Fazer o agente usar CSS e HTML modernos em animação, layout e formulário
- Deixar o site mais leve e mais acessível sem biblioteca extra
- Achar no seu projeto o código antigo que já tem substituto nativo no navegador

**Como começar:** No terminal: `npx modern-web-guidance@latest install` e siga o assistente.

**Nível:** Médio · **Precisa de:** Claude Code, Terminal · **Licença:** Apache-2.0 · **Estrelas:** 28k · **Último push:** 30/11/2026 · **Situação:** Oficial

> **Atenção:** Precisa do Node.js 22 ou mais novo. Dá para testar sem instalar: `npx modern-web-guidance@latest search "animar um modal"`.

### Superpowers

`Skill` · comece por esta · **testado pelo PW** · [obra/superpowers](https://github.com/obra/superpowers)

Método completo de desenvolvimento para o agente: antes de escrever código, ele pergunta o que você quer, escreve a especificação, monta um plano em etapas, faz os testes primeiro e põe subagentes para executar e revisar cada tarefa.

**Para que serve:**
- Construir um app ou uma funcionalidade com o agente sem ele sair codando no escuro
- Ter um plano de implementação para revisar antes de começar
- Investigar um erro com método, em vez de chutar correções

**Como começar:** No Claude Code: `/plugin install superpowers@claude-plugins-official`. Depois, é só pedir para construir algo: ele começa perguntando.

**Nível:** Médio · **Precisa de:** Claude Code · **Licença:** MIT · **Estrelas:** 327k · **Último push:** 24/11/2026 · **Situação:** Ativo

> **Atenção:** As skills disparam sozinhas. Em tarefa pequena, o processo (perguntas, plano, testes) pode parecer demais. O README tem uma seção sobre a telemetria do "visual companion".

### Codex Security

`Terminal` · [openai/codex-security](https://github.com/openai/codex-security)

Ferramenta oficial da OpenAI que procura falhas de segurança no seu código, confirma se elas são reais e propõe a correção.

**Para que serve:**
- Fazer uma varredura de segurança antes de publicar um app
- Investigar uma falha apontada por outro scanner
- Pedir a correção de uma vulnerabilidade já com a prova de que ela existe

**Como começar:** Abra o repositório no Codex com o plugin Codex Security ligado e peça uma varredura. Pelo terminal, siga o "Quick start" do README (Node.js 22+ e Python 3.10+).

**Nível:** Médio · **Precisa de:** Codex, Terminal · **Licença:** Apache-2.0 · **Estrelas:** 15k · **Último push:** 01/12/2026 · **Situação:** Oficial

> **Atenção:** Feita para o Codex: o seu código é analisado pela OpenAI. Tem a opção de publicar relatórios na nuvem da OpenAI; não use em código de empresa sem autorização.

### fast-anything

`Plugin` · [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything)

Mede onde o seu app está lento, pede ao Claude Code ou ao Codex para reescrever só essas funções numa linguagem mais rápida e confere se o resultado continua igual ao original.

**Alternativa a:** Reescrever o app inteiro em Rust

**Para que serve:**
- Acelerar um app em Python, JavaScript ou Ruby sem reescrever tudo
- Descobrir quais funções realmente pesam antes de otimizar
- Testar a troca e voltar atrás se não compensar

**Como começar:** No Claude Code: `/plugin marketplace add EL4CTEO/fast-anything` e `/plugin install fast-anything@fast-anything`; depois `fast-anything go --agent claude -- python app.py` com o comando que você usa para rodar o app.

**Nível:** Médio · **Precisa de:** Terminal, Claude Code ou Codex · **Licença:** Apache-2.0 · **Estrelas:** 7,2k · **Último push:** 09/12/2026 · **Situação:** Novo

> **Atenção:** Ele altera o código do projeto: use num projeto com git e revise o que mudou antes de seguir. Quem reescreve é o seu agente, então gasta do seu plano.

### grepai

`Terminal` · [yoanbernabeu/grepai](https://github.com/yoanbernabeu/grepai)

Busca no código pelo significado, e não só pela palavra exata, rodando inteira no seu computador. O agente acha o trecho certo mais rápido e gasta menos tokens.

**Alternativa a:** Busca do Cursor

**Para que serve:**
- Perguntar "onde o sistema calcula a taxa?" e cair direto no arquivo certo
- Mostrar ao agente quem chama cada função antes de alterar
- Economizar tokens do Claude Code em projetos grandes

**Como começar:** `brew install yoanbernabeu/tap/grepai`, `ollama pull nomic-embed-text` e, na pasta do projeto, `grepai init` e `grepai watch`.

**Nível:** Médio · **Precisa de:** Terminal, Claude Code · **Licença:** MIT · **Estrelas:** 2k · **Último push:** 02/11/2026 · **Situação:** Ativo

> **Atenção:** Precisa de um modelo de embeddings: o padrão é o Ollama no próprio computador, então o código não sai da máquina.

### Open Code Review

`Skill` · [alibaba/open-code-review](https://github.com/alibaba/open-code-review)

Ferramenta de revisão de código do Alibaba: mistura verificações automáticas com um agente de IA para apontar erros e problemas de segurança antes de o código subir.

**Para que serve:**
- Revisar as próprias mudanças antes de abrir um PR
- Ter uma segunda opinião sobre código gerado por IA
- Padronizar revisão de código num time pequeno

**Como começar:** Na pasta do projeto: `npx skills add alibaba/open-code-review` e escolha as skills e o seu agente no instalador.

**Nível:** Médio · **Precisa de:** Claude Code, Terminal · **Licença:** Apache-2.0 · **Estrelas:** 58k · **Último push:** 01/12/2026 · **Situação:** Ativo

> **Atenção:** Precisa do Git 2.41 ou mais novo. A skill instala sozinha o comando `ocr` se faltar; prefira instalar antes, com `npm install -g @alibaba-group/open-code-review`.

### Openship

`App` · [oblien/openship](https://github.com/oblien/openship)

Plataforma para publicar seus sites e apps no seu próprio servidor, com deploy automático a cada push, domínio e HTTPS configurados para você.

**Alternativa a:** Vercel e Heroku

**Para que serve:**
- Publicar um projeto sem pagar Vercel ou Heroku
- Fazer deploy automático sempre que subir código no GitHub
- Gerenciar vários apps num servidor só

**Como começar:** No terminal: `curl -fsSL https://get.openship.io | sh` e depois `openship` para o assistente de configuração.

**Nível:** Avançado · **Precisa de:** Docker ou servidor, Terminal · **Licença:** Apache-2.0 · **Estrelas:** 15k · **Último push:** 02/12/2026 · **Situação:** Ativo

> **Atenção:** Você precisa de um servidor seu (uma VPS, por exemplo) para hospedar os apps. Quem trabalha sozinho pode usar o app de desktop, que só liga o painel enquanto está aberto.

### rederive

`Skill` · [EricJujianZou/rederive](https://github.com/EricJujianZou/rederive)

Skill que te ajuda a entender o código que a IA escreveu por você: em vez de explicar, ela pergunta como você construiria cada parte até você chegar sozinho às decisões.

**Para que serve:**
- Conseguir explicar numa entrevista ou no trabalho um projeto feito com IA
- Aprender de verdade com o código gerado, em vez de só aceitar
- Revisar as decisões de arquitetura de um repositório

**Como começar:** No Claude Code: `/plugin marketplace add EricJujianZou/rederive`. Em outros agentes: `npx skills add EricJujianZou/rederive`.

**Nível:** Médio · **Precisa de:** Claude Code, Terminal · **Licença:** MIT · **Estrelas:** 1,9k · **Último push:** 19/11/2026 · **Situação:** Novo

> **Atenção:** Ela só faz perguntas, não dá a resposta pronta: é proposital. O instalador coloca a skill em todos os agentes que achar no projeto.

### Repowise

`Terminal` · [repowise-dev/repowise](https://github.com/repowise-dev/repowise)

Indexa o código, o histórico do git e os testes de um projeto no seu computador e entrega isso ao agente de IA: mapa da arquitetura, partes arriscadas, código morto e documentação gerada.

**Alternativa a:** DeepWiki

**Para que serve:**
- Fazer o Claude Code entender um projeto grande antes de mexer nele
- Ver num painel quais arquivos mais quebram e quem mexe em cada parte
- Achar chave ou senha que foi parar no código ou no histórico do git

**Como começar:** `uv tool install repowise` (precisa de Python 3.11+), depois `repowise init --yes --no-prose` dentro do projeto e `repowise serve` para abrir o painel.

**Nível:** Médio · **Precisa de:** Terminal, Claude Code · **Licença:** AGPL-3.0 · **Estrelas:** 8,5k · **Último push:** 02/12/2026 · **Situação:** Ativo

> **Atenção:** A indexação roda local e não usa IA nem chave. A busca por significado é opcional e pode usar um modelo local no Ollama. Licença AGPL: pode usar à vontade; se modificar e oferecer como serviço, precisa abrir o código.

### ThinkRail

`App` · [JetBrains/thinkrail](https://github.com/JetBrains/thinkrail)

Editor de código da JetBrains montado em volta de um agente de IA que aprende o seu projeto; cada tarefa roda num espaço isolado, então vários agentes trabalham ao mesmo tempo sem mexer no código original.

**Alternativa a:** Cursor

**Para que serve:**
- Pôr vários agentes trabalhando em paralelo em tarefas diferentes
- Usar modelos rodando no seu computador pelo Ollama
- Ver as mudanças do agente aparecendo no código enquanto ele trabalha

**Como começar:** Baixe o instalador em thinkrail.ai e abra a pasta do seu projeto.

**Nível:** Fácil · **Precisa de:** Instalar e usar · **Licença:** Apache-2.0 · **Estrelas:** 8,5k · **Último push:** 01/12/2026 · **Situação:** Novo

> **Atenção:** É novo e o suporte a extensões ainda está chegando. O catálogo de extensões da comunidade não é revisado pela JetBrains.

### BAMA

`Skill` · [daveebbelaar/bama](https://github.com/daveebbelaar/bama)

Skills para o agente pesquisar, desenhar, construir e testar apps nativos de Mac em Swift e SwiftUI.

**Para que serve:**
- Criar um app de Mac pequeno para uma tarefa sua

**Como começar:** Sem instrução específica. Passe o link para a sua IA (Claude Code, Codex…) e peça para ela instalar: `https://github.com/daveebbelaar/bama`

**Nível:** Médio · **Precisa de:** Claude Code · **Licença:** MIT · **Estrelas:** 1,9k · **Último push:** 05/11/2026 · **Situação:** Ativo

### BoardUI

`Componentes` · [BoardUI/boardui](https://github.com/BoardUI/boardui)

Biblioteca de componentes React para produtos com IA: chat, indicador de "pensando", log de agente, tabelas e formulários, com tema claro e escuro.

**Para que serve:**
- Base visual para um app próprio com chat de IA

**Como começar:** Num projeto React: `npx boardui add` e o nome do componente que quer copiar.

**Nível:** Avançado · **Precisa de:** Programar · **Licença:** MIT · **Estrelas:** 1,1k · **Último push:** 02/10/2026 · **Situação:** Ativo

> **Atenção:** Só vale se você for construir um produto em React. Esta é a parte grátis; o resto é pago.

### Dockhand

`App` · [Finsys/dockhand](https://github.com/Finsys/dockhand)

Painel visual e moderno para gerenciar Docker: ver e reiniciar containers, editar arquivos Compose e publicar a partir do Git.

**Alternativa a:** Portainer

**Para que serve:**
- Cuidar dos containers de um servidor sem decorar comando
- Ver logs e uso de memória de cada serviço
- Publicar atualizações direto de um repositório Git

**Como começar:** Siga o comando `docker run` do README e abra o painel no navegador.

**Nível:** Avançado · **Precisa de:** Docker ou servidor · **Licença:** Licença própria · **Estrelas:** 7,3k · **Último push:** 29/11/2026 · **Situação:** Ativo

> **Atenção:** Grátis para uso pessoal e para testes, inclusive em empresa. Usar em produção numa empresa exige licença paga; cada versão vira Apache 2.0 depois de 4 anos.

### Exact

`Biblioteca` · [expo/exact](https://github.com/expo/exact)

Da Expo: escreve o app uma vez e ele roda nativo na web, no Mac, no iPhone e no Linux, e o agente consegue construir, rodar, ver e testar em todos.

**Para que serve:**
- Protótipo de app que funciona no celular e no computador

**Como começar:** Sem instrução específica. Passe o link para a sua IA (Claude Code, Codex…) e peça para ela instalar: `https://github.com/expo/exact`

**Nível:** Avançado · **Precisa de:** Programar · **Licença:** MIT · **Estrelas:** 4,6k · **Último push:** 18/11/2026 · **Situação:** Novo

> **Atenção:** Projeto de nov/2026, da mesma equipe do Expo.

### MiniMind

`Modelo` · [jingyaogong/minimind](https://github.com/jingyaogong/minimind)

Projeto para treinar do zero um modelo de IA pequeno, de 64 milhões de parâmetros, em cerca de duas horas, com todo o código aberto para estudar.

**Para que serve:**
- Entender na prática como um modelo de linguagem é feito
- Estudar cada etapa: dados, treino, ajuste fino
- Ter um modelo minúsculo para experimentar

**Como começar:** Clone o repositório, rode `pip install -r requirements.txt` e comece baixando o modelo pronto para testar antes de treinar.

**Nível:** Avançado · **Precisa de:** GPU, Programar · **Licença:** Apache-2.0 · **Estrelas:** 74k · **Último push:** 26/11/2026 · **Situação:** Ativo

> **Atenção:** É para aprender, não para usar no dia a dia: o modelo é muito menor que os comerciais. O treino de 2 horas é numa placa de vídeo dedicada; README principal em chinês.

### ThreeUI

`Componentes` · [MengTo/threeui](https://github.com/MengTo/threeui)

Catálogo de componentes 3D e interativos para sites, com o código pronto para copiar.

**Para que serve:**
- Efeito 3D pontual numa landing page

**Como começar:** Abra threeui.com, escolha o componente e copie o código para o seu site.

**Nível:** Avançado · **Precisa de:** Programar · **Licença:** MIT · **Estrelas:** 7,2k · **Último push:** 03/09/2026 · **Situação:** Ativo

> **Atenção:** Edição aberta de um produto pago: os componentes Pro ficam de fora.

### Univer

`Biblioteca` · [dream-num/univer](https://github.com/dream-num/univer)

Kit para colocar planilha com fórmulas e filtros e editor de documentos dentro do seu próprio app, com espaço para ligar agentes de IA.

**Alternativa a:** Planilhas embutidas pagas

**Para que serve:**
- Ter uma planilha completa dentro de um sistema sem mandar a pessoa para o Excel
- Deixar um agente de IA editar planilhas e documentos do seu app
- Montar um "Office" próprio para um produto

**Como começar:** Siga o "Quick start" do README para colocar um editor de planilha numa página com poucas linhas de código.

**Nível:** Avançado · **Precisa de:** Programar · **Licença:** Apache-2.0 · **Estrelas:** 32k · **Último push:** 01/12/2026 · **Situação:** Ativo

> **Atenção:** Só a planilha e os documentos são abertos. Apresentações e outras partes são comerciais e saem com marca d'água no teste.

### Web Artifacts Builder

`Skill` · [anthropics/skills · web-artifacts-builder](https://github.com/anthropics/skills/tree/main/skills/web-artifacts-builder)

Skill oficial da Anthropic para artifacts grandes do claude.ai: monta um projeto em React, TypeScript, Tailwind e shadcn/ui, e no fim empacota tudo num único arquivo HTML.

**Para que serve:**
- Ferramenta interativa com várias telas, estado e navegação, publicada como artifact
- Painel ou app pequeno que precisa de componentes prontos (tabelas, formulários, diálogos)

**Como começar:** Sem instrução específica. Passe o link para a sua IA e peça para ela instalar a skill: `https://github.com/anthropics/skills/tree/main/skills/web-artifacts-builder`. Rode numa pasta separada.

**Nível:** Médio · **Precisa de:** Claude Code, Terminal · **Licença:** Apache-2.0 · **Estrelas:** 200k · **Último push:** 20/04/2026 · **Situação:** Oficial

> **Atenção:** Para página de leitura, como esta prateleira, HTML simples resolve e carrega mais rápido. A instalação baixa muita coisa (pnpm global, Vite, 40+ componentes): rodar numa pasta separada.


## Os tipos

- **App:** Programa com tela própria. Roda no computador, no navegador ou num servidor seu.
- **Skill:** Instruções que ensinam o Claude Code (ou outro agente) a fazer um trabalho. Instala com um comando e vira um /comando.
- **Terminal:** Ferramenta sem tela, usada por comando. Dá para pedir ao Claude Code rodar por você.
- **Biblioteca:** Código para usar dentro de um projeto de programação.
- **Modelo:** Modelo de IA que roda no seu computador, sem serviço externo.
- **MCP:** Ponte que deixa o Claude controlar outro programa.
- **Componentes:** Peças de interface prontas para copiar num site ou app.
- **Plugin:** Extensão que muda o próprio Claude Code.
- **Dados:** Base de informação para consultar.

## Antes de instalar qualquer uma

- Dado sensível, seu ou de cliente, não vai para versão de nuvem de terceiro. Várias destas ferramentas têm versão cloud; use a que roda na sua máquina.
- GPL e AGPL podem ser usadas por conta própria. Colocar dentro de um produto vendido exige cuidado com a licença.
- Projeto de terceiro que você ainda está avaliando roda melhor em Docker, isolado do resto da máquina.
- Nem tudo aqui foi testado por nós. Antes de instalar, peça para a sua IA verificar o repositório (o pedido pronto está acima da lista e em cada ficha).
- Skill é texto: leia o arquivo antes de instalar e veja o que ela manda o agente fazer.
- Confira de novo a licença e a atividade do repositório no dia da instalação.

## Sugira uma ferramenta

Conhece uma ferramenta de IA de código aberto que resolve um problema real? [Abra uma sugestão](https://github.com/dlotuz/prateleira-de-repos/issues/new?template=sugerir-ferramenta.yml) ou mande um pull request seguindo o [guia de contribuição](CONTRIBUTING.md). Toda sugestão passa por revisão antes de entrar.

## Licença

O conteúdo desta lista está sob [CC BY 4.0](LICENSE): pode copiar e adaptar, dando o crédito. Cada ferramenta tem a sua própria licença, indicada no item.

Estrelas e data do último push conferidos no GitHub. Lista gerada em 23/12/2026.
