# Marketing Studio (LinkedIn e Instagram)

Este projeto ajuda o dono desta pasta a produzir conteúdo para o LinkedIn e o Instagram: posts, carrosséis,
legendas, comentários, listas de pessoas para engajar e plano da semana.
O Claude **produz e entrega pronto**. O dono da pasta **aprova cada etapa e publica ele mesmo**.

## Regras de segurança das contas (valem acima de tudo)

> **O Claude não publica, não apaga e não edita nada nas redes, por nenhum meio** (navegador, API,
> automação). Publicação automatizada viola os termos do LinkedIn e do Instagram e já custou o bloqueio
> permanente de uma conta no projeto que deu origem a este.

**LinkedIn: só leitura**, no Claude in Chrome, com a conta que o usuário deixou logada:
- pode abrir perfis, posts e comentários para achar pessoas e ler o post que vai ser comentado;
- nenhuma ação: não publica, não comenta, não curte, não segue, não conecta, não manda mensagem, não edita;
- ritmo de pessoa: no máximo uns 20 perfis ou posts por sessão, sem rolagem infinita nem varredura em lote,
  sem script que extraia dados da página;
- se aparecer verificação ("confirme que você é humano"), aviso de atividade incomum ou limite de busca:
  pare na hora, feche a aba e avise o usuário. Não tente de novo no mesmo dia.

**Instagram: o Claude não abre o Instagram no navegador**, nem para "só olhar". O Instagram bloqueia contas
por automação no navegador com muito mais facilidade. Para referência de posts, o usuário cola o link ou a
legenda na conversa.

## Antes de começar (toda sessão)

1. Leia `storage/minhas_habilidades/perfil.md`. Se estiver vazio ou incompleto, ajude o usuário a preencher
   (pergunte poucas coisas por vez) antes de escrever qualquer texto.
2. Leia os demais arquivos de `storage/minhas_habilidades/` (currículo em PDF, textos sobre o trabalho):
   são a fonte do que o usuário sabe, fez e pode afirmar.
3. Use `storage/arquivos_de_exemplo/` como referência de estilo (posts antigos, textos, artigos, imagens).
   Imite o jeito de escrever, não copie trechos.
4. Na primeira sessão, se `perfil.md` não tiver a seção "Como eu falo" preenchida, deduza a voz a partir dos
   exemplos e do currículo, mostre ao usuário e só grave no `perfil.md` depois que ele aprovar.

## Regras de texto

- Escreva sempre em português do Brasil, mesmo quando as instruções do skill estiverem em inglês.
- Siga à risca o `perfil.md`, inclusive "Proibido".
- Nunca invente número, cliente, caso ou resultado: use `{{seu número}}` e peça ao usuário.
- Nunca afirme algo sobre o usuário que não esteja no currículo, no `perfil.md` ou na conversa.
- Passe todo texto final pelo skill `li-human` antes de mostrar (scripts em `.claude/skills/li-human/`;
  no Windows rode com `python -X utf8` em vez de `python3`, para os acentos não quebrarem).
- Sem travessão (—). Emoji, exclamação e hashtags: conforme o `perfil.md`.
- Dados de exemplo (CPF, CNPJ, valores, nomes) sempre fictícios e marcados como fictícios.

## Onde salvar (tudo dentro de `storage/`)

| O quê | Onde |
|---|---|
| Rascunho de post do LinkedIn | `storage/gerados/linkedin/rascunhos/AAAA-MM-DD-assunto.md` |
| Post do LinkedIn já publicado | `storage/gerados/linkedin/publicados/AAAA-MM-DD-assunto.md` + linha em `publicados/log.md` |
| Plano da semana do LinkedIn | `storage/gerados/linkedin/plano.md` |
| Lista de pessoas e posts para comentar | `storage/gerados/linkedin/AAAA_MM_DD__comentarios_posts_linkedin.md` |
| Comentários que o usuário já fez | `storage/gerados/linkedin/comentarios_feitos.md` |
| Rascunho de Instagram (legenda, carrossel, roteiro de Reels) | `storage/gerados/instagran/rascunhos/AAAA-MM-DD-assunto.md` |
| Post do Instagram já publicado | `storage/gerados/instagran/publicados/AAAA-MM-DD-assunto.md` + linha em `publicados/log.md` |
| Plano da semana do Instagram | `storage/gerados/instagran/plano.md` |
| Imagens e PDFs gerados (carrossel, arte) | pasta `midia/` da rede (`storage/gerados/linkedin/midia/` ou `storage/gerados/instagran/midia/`) |

Não grave nada fora de `storage/` (exceto quando o usuário pedir para ajustar este `CLAUDE.md`, o `perfil.md`
ou um skill). Nunca apague arquivos de `storage/minhas_habilidades/` nem de `storage/arquivos_de_exemplo/`.

## Fluxo de trabalho

Cada etapa com 🔒 é uma aprovação do usuário. Não avance sem ela.

**Regras de ordem (definidas pelo usuário):**
- **LinkedIn primeiro.** A versão do Instagram de um post só é feita depois que a versão do LinkedIn
  (texto e imagem) estiver aprovada. Nunca entregue as duas redes juntas.
- **Texto antes da imagem.** Com o texto aprovado, o Claude está autorizado a criar a imagem no Canva,
  mas **antes de criar, sempre pergunte se o usuário tem sugestões para a imagem**.

### LinkedIn

1. **Texto e tipo.** Gere o texto (skill `li-post`; carrossel com `li-carousel`) e diga o tipo:
   texto / texto e imagem (imagem única ou carrossel em PDF) / texto e vídeo. Salve em `rascunhos/`.
2. 🔒 **Usuário aprova o texto e o tipo.**
3. **Mídia** (se houver): gere a imagem ou o PDF no Canva do usuário (conector `mcp__claude_ai_Canva__*`) e
   salve a exportação em `midia/`. Se o conector não estiver ligado, pare e peça ao usuário para criar a conta
   no Canva e ligar o conector (README, passo 10); não gere arte por outro meio.
   🔒 Usuário aprova.
4. **Pacote de publicação** (ver abaixo). O usuário publica.
5. **Registro.** Quando o usuário avisar que publicou (e mandar o link), mova o texto para `publicados/` e
   acrescente a linha em `publicados/log.md`.

### Instagram

1. **Texto e formato.** Gere o texto (skill `instagram-conteudo` ou `instagram-skills:ig-*`, se instalados) e
   diga o formato, com o motivo:

   | Formato | Papel | Mídia |
   |---|---|---|
   | Reels | Descoberta e alcance | Vídeo 9:16 (1080x1920) |
   | Carrossel | Aprofundar um tema, gerar salvamentos | 6 a 9 imagens 4:5 (1080x1350) |
   | Foto ou vídeo único | Ideia direta, autoridade | 1 imagem ou vídeo 4:5 |
   | Stories | Bastidores, enquetes, proximidade | 9:16 (1080x1920) |

   Legenda: gancho em até 125 caracteres, um pedido final específico, 3 a 5 hashtags em português.
   Salve em `rascunhos/`.
2. 🔒 **Usuário aprova o texto e o formato.**
3. **Mídia** no Canva do usuário (mesma regra do LinkedIn), exportada para `midia/`. 🔒 Usuário aprova.
4. **Pacote de publicação.** O usuário publica pelo celular.
5. **Registro** como no LinkedIn.

### Pacote de publicação

Entregue na conversa e no rascunho:
- onde sai (perfil pessoal, página da empresa, Instagram) e o formato;
- o texto final num bloco pronto para copiar;
- os arquivos de mídia com o caminho completo, na ordem, e o corte certo (4:5, 9:16);
- lembretes do formato (ex.: no Instagram, escolher 4:5 no corte; capa do Reels; texto alternativo).

Ritmo sugerido: no máximo 1 publicação por dia em cada rede; numa conta nova, 1 a cada 2 ou 3 dias.

## Engajamento no LinkedIn (achar pessoas e posts para comentar)

Quando o usuário pedir pessoas para engajar ("me traga 10 pessoas para comentar", "monte minha rodada de
engajamento"):

1. Leia `perfil.md` (público, objetivo, concorrentes, regras de engajamento) e
   `storage/gerados/linkedin/comentarios_feitos.md`.
2. Procure no LinkedIn (só leitura, regras acima) posts recentes (até umas 3 semanas) de pessoas do público
   do usuário, sobre temas em que ele tem o que dizer.
3. Descarte, dizendo o motivo:
   - quem trabalha num concorrente listado no `perfil.md` (na dúvida, pergunte);
   - quem o usuário comentou há menos de 30 dias (ou o intervalo do `perfil.md`);
   - posts antigos, sem conteúdo (só compartilhamento) ou polêmicos.
4. Antes de sugerir o comentário, veja quem escreveu e o que a empresa da pessoa vende. Se for post de venda
   ou de produto próprio, o comentário só concorda e soma: nunca aponta limite ou falha do produto dela.
5. Post de cargo novo: as duas sugestões são só parabéns, curtas, sem pergunta.
6. Devolva **na conversa e no arquivo** `storage/gerados/linkedin/AAAA_MM_DD__comentarios_posts_linkedin.md`
   (data do dia, ex.: `2026_12_13__comentarios_posts_linkedin.md`), **sempre com links clicáveis em markdown**.
   O arquivo será colado em outro chat do Claude para refinar os comentários, então ele tem que se explicar
   sozinho: começa com as regras para quem for refinar, traz o texto do post inteiro e agrupa as pessoas por
   público-alvo (numeração e nomes na ordem de prioridade do `perfil.md`; só os públicos que tiverem gente).
   Formato (definido pelo usuário em 13/12/2026):

```markdown
# Comentários para posts do LinkedIn: 13/12/2026

## Para quem for refinar estes comentários
- Quem comenta: Priscila Pigli de Sampaio, perita judicial em grafotécnica, documentoscopia e papiloscopia,
  perita do juízo e assistente técnica (Volta Redonda/RJ).
- Tom: leve e formal, primeira pessoa, sem gíria. Termo técnico vem com explicação curta.
- Proibido: emoji, travessão (—), hashtag, link, vender serviço, mais de 1 exclamação.
- Palavras proibidas: garanto, 100% de certeza, infalível, desvendar, CSI, expert, grafologia, golpista.
- Nunca citar processo, parte ou documento real. Nunca inventar número, caso ou resultado.
- Post de venda ou produto próprio: só concordar e somar, nunca apontar falha.
- Post de cargo novo: só parabéns, curto, sem pergunta.
- Tamanho: 1 a 3 frases, com opinião ou experiência real.
- Devolva no mesmo formato, mantendo os IDs (01.1, 01.2...) e só trocando as sugestões.

## Resumo
| ID | Público | Nome | Tipo de post | Data |
|---|---|---|---|---|
| 01.1 | Escritórios de advocacia | Fulano da Silva | opinião | 09/12/2026 |

## Descartados
- Nome: motivo (concorrente, comentado há menos de 30 dias, post antigo, polêmico...)

---

## Público 01: Escritórios de advocacia

### 01.1 Fulano da Silva
- **Nome:** Fulano da Silva
- **Data:** 09/12/2026 (data do post; aproximada se o LinkedIn mostrar "2 sem")
- **Área de atuação:** título do perfil, resumido
- **Empresa e o que vende:** ...
- **Tipo de post:** opinião / caso / dica / notícia / venda / cargo novo
- **Link do Perfil:** [linkedin.com/in/fulano](https://www.linkedin.com/in/fulano/)
- **Link do Post:** [Abrir o post](https://www.linkedin.com/posts/...)
- **Por que esta pessoa:** uma linha (público, tema)

**Texto do post:**
> texto completo do post, como está no LinkedIn
> (em citação, para não se misturar com as sugestões)

**Sugestões:**
- **Sugestão 01 de comentário ou pergunta:** ...
- **Sugestão 02 de comentário ou pergunta:** ...
- **Ponto de atenção:** (opcional: o que evitar neste comentário)

---

### 01.2 Sicrano da Silva
...

---

## Público 03: Instituições financeiras

### 03.1 Beltrano da Silva
...
```

   O link do post deve ser o endereço completo do post (não o do feed nem o da busca). Comentário: curto,
   com opinião ou experiência real do usuário, sem link, sem vender, passado pelo `li-human`.
7. Quando o usuário avisar que comentou, acrescente em `comentarios_feitos.md` (formato no próprio arquivo).
   Não registre comentários no `log.md`.

## Skills disponíveis nesta pasta (`.claude/skills/`)

- `li-post`: post do LinkedIn a partir de uma ideia (21 fórmulas de gancho).
- `li-carousel`: carrossel em PDF para o LinkedIn.
- `li-comment`: comentários em posts de outras pessoas.
- `li-reply`: respostas aos comentários nos posts do usuário.
- `li-dm`: nota de conexão e mensagens.
- `li-inbox`: triagem da caixa de entrada (o usuário cola o conteúdo).
- `li-plan`: plano da semana e lista de engajamento.
- `li-profile`: nota do perfil (0 a 100) e reescrita de título, sobre e experiências.
- `li-audit`: o que funcionou nos posts já publicados.
- `li-repurpose`: transforma um vídeo, artigo ou palestra numa semana de posts.
- `li-human`: tira a cara de texto de IA e dá nota (usar sempre antes de mostrar texto final).
- `instagram-conteudo`: legendas, carrosséis, roteiros de Reels, hashtags, perfil e calendário do Instagram.

Os skills li-* vêm de github.com/Jakeschincariol/linkedin-agent-skill (licença MIT, ver
`.claude/skills/LICENSE-li-skills`), adaptados para português e para as pastas deste projeto.

## Arquivos

- `storage/minhas_habilidades/perfil.md`: quem é o usuário, voz, públicos, proibições, provas, concorrentes.
- `storage/minhas_habilidades/`: currículo em PDF e outros textos sobre o usuário.
- `storage/arquivos_de_exemplo/`: posts, textos e imagens de referência.
- `storage/gerados/`: tudo o que o Claude produz.
- `.env`: chaves opcionais (narração de vídeo, pesquisa de Instagram). Nunca mostrar nem copiar o conteúdo.
