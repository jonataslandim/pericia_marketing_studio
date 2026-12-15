# Marketing Studio: LinkedIn e Instagram com o Claude

Uma pasta pronta para o Claude escrever seus posts, carrosséis, legendas e comentários no seu jeito de falar,
montar o plano da semana e encontrar no LinkedIn pessoas e posts para você comentar.

**O Claude escreve. Você aprova e publica.** Ele nunca publica, comenta, curte ou manda mensagem por você.

---

## O que você vai precisar

| Item | Para quê | Obrigatório? |
|---|---|---|
| Conta no Claude, plano **Pro ou Max** (claude.ai) | Usar o Claude Code e o Claude in Chrome | Sim |
| **VS Code** com a extensão **Claude Code** (ou o app Claude para desktop) | Conversar com o Claude dentro desta pasta | Sim |
| **Python 3.10 ou mais novo** | O "humanizador" de textos (skill `li-human`) | Sim |
| **Google Chrome** com a extensão **Claude in Chrome** | O Claude ler o LinkedIn para achar pessoas e posts | Só para o engajamento |
| Conta no **Canva** (canva.com) ligada ao claude.ai | Criar as artes: imagens, carrosséis e capas | Sim, para criar artes |
| Chaves no `.env` (ElevenLabs, Apify) | Narração de vídeo e pesquisa de Instagram | Não |

---

## Passo a passo

### 1. Copie a pasta

Copie a pasta `marketing_studio` inteira para o seu computador, por exemplo em `C:\marketing_studio\`
(no Mac, `~/marketing_studio/`). O nome da pasta pode ser outro.

### 2. Instale o Python

- Baixe em https://www.python.org/downloads/ e instale.
- No Windows, marque **"Add Python to PATH"** na primeira tela do instalador.
- Para conferir, abra o terminal (Windows: tecla Windows, digite `cmd`) e rode `python --version`.

### 3. Instale o VS Code e o Claude Code

1. Baixe o VS Code em https://code.visualstudio.com/ e instale.
2. No VS Code, abra **Extensões** (`Ctrl+Shift+X`), procure **Claude Code** (da Anthropic) e instale.
3. Clique no ícone do Claude na barra lateral e entre com a sua conta do claude.ai.
4. Em **Arquivo > Abrir Pasta**, abra a pasta `marketing_studio`. É importante abrir **esta pasta**: é assim
   que o Claude lê o `CLAUDE.md` com as regras do projeto.

> Programadores que preferem o terminal: `npm install -g @anthropic-ai/claude-code`, depois `cd` até a pasta
> e `claude`.

### 4. (Opcional) Instale os skills extras de Instagram

Os skills de LinkedIn e o `instagram-conteudo` já vêm dentro da pasta (`.claude/skills/`). Para ter também os
skills `ig-*` (hashtags, análise de gancho, perfil, público), digite na conversa com o Claude:

```
/plugin marketplace add sergebulaev/instagram-skills
/plugin install instagram-skills@instagram-skills
```

Para vídeo (Reels e vídeo no LinkedIn), o plugin HyperFrames:

```
/plugin marketplace add heygen-com/hyperframes
/plugin install hyperframes@hyperframes
```

Depois de instalar, feche e abra o Claude de novo.

### 5. Coloque o seu currículo e informações sobre você

Pasta: **`storage/minhas_habilidades/`**

- Seu **currículo em PDF** (ex.: `curriculo.pdf`). Pode ser o PDF exportado do próprio LinkedIn
  (no seu perfil: **Mais > Salvar como PDF**).
- Qualquer outro texto que você quer que o Claude saiba sobre você: serviços, portfólio, cursos, palestras,
  casos (sem dados sigilosos), certificações.
- Preencha o arquivo **`perfil.md`** que já está na pasta. É o arquivo mais importante: links das suas redes,
  para quem você escreve, como você fala, o que não pode ser dito, concorrentes. Se preferir, peça ao Claude:
  *"me ajude a preencher o meu perfil.md"*, e ele faz as perguntas.

### 6. Coloque exemplos de textos seus

Pasta: **`storage/arquivos_de_exemplo/`**

- Posts antigos seus (copie o texto num `.txt` ou `.md`, ou salve print/PDF).
- Textos, artigos, apresentações, laudos ou e-mails que **soam como você** (tire dados de cliente antes).
- Posts de outras pessoas cujo estilo você gosta (diga no nome do arquivo, ex.: `referencia_fulano.txt`).

Três a cinco exemplos já fazem diferença. É daqui que o Claude aprende o seu jeito de escrever.

### 7. Coloque os links das suas redes

No `storage/minhas_habilidades/perfil.md`, seção **"Minhas redes"**:

- LinkedIn: `https://www.linkedin.com/in/seu-usuario/`
- Instagram: `https://www.instagram.com/seu-usuario/`

### 8. Deixe o LinkedIn logado no Chrome (só para o engajamento)

Para o Claude encontrar pessoas e posts para você comentar, ele precisa **ler** o LinkedIn pelo seu Chrome:

1. Instale a extensão **Claude in Chrome** na Chrome Web Store e entre com a mesma conta do claude.ai.
2. No mesmo Chrome, entre no **LinkedIn** e deixe a sessão aberta (marque "manter conectado").
3. Deixe o Chrome aberto enquanto pede a rodada de engajamento. O Claude abre uma aba própria.

O que o Claude faz e não faz no LinkedIn:

- **Faz:** abre perfis e posts para ler, no máximo uns 20 por sessão, em ritmo de pessoa.
- **Não faz:** não publica, não comenta, não curte, não segue, não conecta, não manda mensagem.
- Se o LinkedIn pedir verificação ("confirme que você é humano") ou avisar de atividade incomum, ele para,
  fecha a aba e avisa você. Nesse dia, não peça de novo.

> **Instagram: não deixe o Claude abrir.** O Instagram bloqueia contas por automação no navegador com
> facilidade (a conta do projeto que deu origem a esta pasta foi desabilitada para sempre). O Claude escreve
> legendas, carrosséis e roteiros, e **você** publica pelo celular. Se quiser que ele analise um post, cole o
> link ou a legenda na conversa.

### 9. (Opcional) Chaves no `.env`

Só se for usar narração de vídeo ou pesquisa de Instagram:

1. Copie `.env.example` para um arquivo chamado `.env` na mesma pasta.
2. Preencha as chaves que for usar (instruções dentro do arquivo).
3. Nunca envie o `.env` para ninguém.

### 10. Crie sua conta no Canva e ligue ao Claude (para as artes)

Todas as artes (imagem do post, carrossel do LinkedIn e do Instagram, capa de Reels, Stories) são criadas no
**Canva**, na **sua** conta. Sem ela, o Claude entrega só o texto.

1. Crie uma conta em https://www.canva.com/ (a gratuita funciona; a Pro libera mais modelos, fontes e o
   kit de marca com suas cores e logo).
2. Em claude.ai, abra **Configurações > Conectores**, ligue o **Canva** e entre com a mesma conta do Canva.
3. As artes ficam salvas no seu Canva (editáveis) e o Claude exporta as imagens para
   `storage/gerados/linkedin/midia/` ou `storage/gerados/instagran/midia/`.

### 11. Primeira conversa

Com a pasta aberta no VS Code, abra o Claude e mande:

```
Leia o CLAUDE.md, o meu perfil.md, o meu currículo e os exemplos. Me diga o que falta no meu perfil
e me mostre como você descreveria o meu jeito de escrever.
```

Revise o que ele propôs. Quando estiver bom, diga "pode gravar no perfil.md".

---

## O que pedir ao Claude (exemplos)

**LinkedIn**
- *"Escreva um post sobre [ideia]. Me dê 3 ganchos."* (skill `li-post`)
- *"Transforme este texto num carrossel em PDF."* (skill `li-carousel`)
- *"Monte o meu plano da semana no LinkedIn."* (skill `li-plan`)
- *"Dê nota ao meu perfil do LinkedIn e reescreva o título e o sobre."* (skill `li-profile`; cole o texto do
  seu perfil ou deixe ele ler pelo Chrome)
- *"Me traga 10 pessoas e posts para eu comentar hoje."* (engajamento, ver abaixo)
- *"Responda os comentários do meu último post."* (skill `li-reply`; cole os comentários)

**Instagram**
- *"Escreva a legenda de um carrossel sobre [tema]."*
- *"Monte um carrossel de 7 páginas sobre [tema]."*
- *"Roteiro de Reels de 30 segundos sobre [tema]."*
- *"Plano da semana no Instagram."*

**Depois de publicar**
- *"Publiquei, o link é [link]."* O Claude move o texto para `publicados/` e registra no `log.md`.
- *"Comentei no post da Fulana."* O Claude registra em `comentarios_feitos.md`.

Toda etapa espera o seu "ok": primeiro o texto, depois a imagem ou o vídeo, por fim o pacote pronto para
publicar (texto para copiar, arquivos na ordem, lembretes do formato).

---

## Como vêm as pessoas e posts para engajar

Na conversa e no arquivo `storage/gerados/linkedin/AAAA_MM_DD__comentarios_posts_linkedin.md`
(ex.: `2026_12_13__comentarios_posts_linkedin.md`). Os links de perfil e de post são clicáveis.

O arquivo foi pensado para ser colado em outro chat do Claude, que refina os comentários. Por isso ele
se explica sozinho:
- no topo, as regras para quem for refinar (seu tom, palavras proibidas, sem emoji, travessão nem link);
- uma tabela de resumo e a lista de descartados, com o motivo;
- as pessoas agrupadas por público-alvo (01 Escritórios de advocacia, 03 Instituições financeiras...),
  cada uma com um ID (01.1, 01.2...) para o outro chat devolver na mesma ordem;
- o texto do post inteiro, em citação.

Cada pessoa vem num bloco assim (dados fictícios):

```markdown
## Público 01: Escritórios de advocacia

### 01.1 Maria Exemplo
- **Nome:** Maria Exemplo
- **Data:** 09/12/2026
- **Área de atuação:** Advogada de direito bancário no Escritório Fictício
- **Empresa e o que vende:** escritório de advocacia bancária
- **Tipo de post:** opinião
- **Link do Perfil:** [linkedin.com/in/maria-exemplo](https://www.linkedin.com/in/maria-exemplo/)
- **Link do Post:** [Abrir o post](https://www.linkedin.com/posts/maria-exemplo_...)
- **Por que esta pessoa:** público-alvo, falou de um tema que você domina

**Texto do post:**
> texto completo do post

**Sugestões:**
- **Sugestão 01 de comentário ou pergunta:** ...
- **Sugestão 02 de comentário ou pergunta:** ...
```

O modelo completo do arquivo está no `CLAUDE.md`, seção "Engajamento no LinkedIn".

Regras que o Claude segue ao montar a lista:
- não sugere quem você comentou há menos de **30 dias** (lê `comentarios_feitos.md`);
- não sugere comentário em post de **concorrente** (lista no `perfil.md`);
- em post de venda, o comentário só concorda e soma, nunca aponta falha do produto da pessoa;
- em post de **cargo novo**, só parabéns, sem pergunta.

Você abre o post pelo link, escolhe (ou ajusta) a sugestão e comenta você mesmo.

---

## Onde fica cada coisa

```
marketing_studio/
├── CLAUDE.md                     regras do projeto (o Claude lê sozinho)
├── README.md                     este arquivo
├── .env.example                  modelo das chaves opcionais
├── .claude/skills/               skills de LinkedIn (li-*) e de Instagram
└── storage/
    ├── minhas_habilidades/       VOCÊ coloca: currículo PDF, perfil.md, textos sobre você
    ├── arquivos_de_exemplo/      VOCÊ coloca: posts e textos de referência
    └── gerados/                  o CLAUDE coloca tudo o que produz
        ├── linkedin/
        │   ├── rascunhos/        posts em aprovação
        │   ├── publicados/       posts publicados + log.md
        │   ├── midia/            imagens e PDFs de carrossel
        │   ├── plano.md          plano da semana
        │   ├── AAAA_MM_DD__comentarios_posts_linkedin.md   pessoas e posts para comentar
        │   └── comentarios_feitos.md
        └── instagran/
            ├── rascunhos/
            ├── publicados/       + log.md
            ├── midia/
            └── plano.md
```

---

## Cuidados

- **Publique no máximo 1 vez por dia em cada rede**; em conta nova, 1 a cada 2 ou 3 dias.
- **Revise todo texto antes de publicar.** O Claude não inventa números (deixa `{{seu número}}` para você
  completar), mas quem assina é você.
- **Sigilo profissional:** não coloque em `storage/` laudos, processos, dados de clientes ou código de
  empresa que você não pode compartilhar. O que estiver na pasta pode ser lido pelo Claude.
- **Não suba `storage/` nem o `.env` para um repositório público.** O `.gitignore` já deixa esses arquivos
  de fora.

---

## Problemas comuns

| Problema | O que fazer |
|---|---|
| O Claude não segue as regras do projeto | Confira se abriu a pasta `marketing_studio` (e não uma pasta acima dela) |
| `python` não é reconhecido | Reinstale o Python marcando "Add Python to PATH" e reabra o VS Code |
| O Claude não consegue abrir o LinkedIn | Chrome aberto, extensão Claude in Chrome conectada e LinkedIn logado no mesmo Chrome |
| O LinkedIn pediu verificação | Faça a verificação você mesmo e não peça engajamento de novo nesse dia |
| O texto não parece meu | Coloque mais exemplos em `arquivos_de_exemplo/` e ajuste "Como eu falo" no `perfil.md` |
| `/plugin` não funciona | Atualize a extensão Claude Code e tente de novo |

---

## Créditos

- Skills `li-*`: [linkedin-agent-skill](https://github.com/Jakeschincariol/linkedin-agent-skill), de Jake
  Schincariol (MIT), adaptados para português.
- `instagram-conteudo` e `ig-*`: adaptados de [instagram-skills](https://github.com/sergebulaev/instagram-skills),
  de Sergey Bulaev (MIT).
