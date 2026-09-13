# Lirabook — Downloads (Beta)

Este repositório publica os **instaladores oficiais** do [Lirabook](https://lirabook.vercel.app), ambiente de escrita criativa. O código-fonte é mantido em repositório privado durante a fase beta.

## Baixar

➡️ **[Última versão para macOS (Intel + Apple Silicon)](https://github.com/mmarroni/lirabook-releases/releases/latest)**

Link direto, sempre para a versão mais nova: [`Lirabook-macOS-universal.dmg`](https://github.com/mmarroni/lirabook-releases/releases/latest/download/Lirabook-macOS-universal.dmg)

O app ainda não é notarizado pela Apple: no primeiro uso, clique com o botão direito no `Lirabook.app` → **Abrir**. O passo a passo completo acompanha cada release (`COMO-INSTALAR.txt`). Para atualizar, arraste o novo Lirabook para Aplicativos por cima do atual — seus arquivos não são tocados (o livro vive na sua pasta, não dentro do app).

Também dá para usar no navegador (Chrome/Edge) e no celular, sem instalar nada: **<https://lirabook.vercel.app/app/>**.

## O que há de novo

**2.66.2 · 2026-09-13 — Histórico de metas protegido.** Uma leitura que falhasse (por exemplo, o Dropbox trocando o arquivo no meio da sincronização) podia apagar o histórico de palavras por dia. Agora, se o app não consegue ler o histórico, ele não grava nada por cima: as palavras daquele momento ficam guardadas e entram na próxima gravação. Inclui a 2.66.1.

**2.66.1 · 2026-09-12 — Conserto no app do macOS.** Ao criar um projeto novo depois de fechar outro, a Timeline mostrava as colunas do projeto anterior (em vez de "Caderno 1"). Corrigido; nenhum arquivo seu foi afetado. Inclui tudo da 2.66.0 abaixo.

**2.66.0 · 2026-09-12 — Skin "Anotações": o Lirabook como caderno e planner.** Ao criar um projeto, a primeira Skin é **Anotações** (recomendada para começar): um clique e o projeto nasce. São as mesmas abas, com outros nomes — na Timeline, **Cadernos** e **Notas** (o projeto começa com "Caderno 1"); a aba Manuscrito vira **Cadernos** e mostra o conteúdo de cada um; a Biblioteca tem Anotações, Ideias, Pessoas, Projetos, Referências, Lugares e Reuniões. Exporta DOCX, PDF e ePub com a tipografia de Livros. O tour da beta e o guia **Comece aqui** (novo botão **?** na barra) falam na língua da sua Skin. Livros e Acadêmico/ABNT seguem como eram.

**2.65.0 · 2026-09-12 — Fundação das Skins.** Sem mudança visual: 288 cores fixas viraram tokens, então uma futura Skin poderá trocar a paleta inteira. Inclui a **2.64.1**: corretor ortográfico ligado por padrão nos três editores, **Shift+Enter** = quebra de linha (Enter = parágrafo) e criar projeto sempre escolhendo a Skin — também no Dropbox e no celular.

**2.63.0 · 2026-09-10 — Nuvem sem espera.** Sincronização por delta ao voltar ao app; política de privacidade visível (2.62.0); erro do Dropbox explicado em vez de silêncio (2.61.3).

**2.61.2 · 2026-09-08 — Leitura do Manuscrito redonda.** O texto inteiro segue a tipografia escolhida no estilo do documento (antes, trechos depois de uma âncora de cena saíam na fonte da interface); **Enter = parágrafo** na leitura e na exportação, então o espaço entre parágrafos passa a valer; o painel de Estilo não fecha mais sozinho ao ajustar sliders no app do macOS.

**2.61.1 · 2026-09-08 — Timeline fluida com Pool de Cenas, e a mesa em todo o app.** Mover cena responde na hora, com linha indicando onde cai; colunas também se movem com indicador e rolagem automática na borda; criar é de cima para baixo. **Pool de Cenas** (cena sem lugar não conta no livro), "Transformar em cena" no card do Editor, card com toda a Bíblia. Arrastar da Biblioteca voltou a funcionar. A mesa texturizada virou a superfície do app inteiro e os painéis de cenas flutuam sem empurrar o texto.

**2.55.0 — Estilo do documento.** Painel 🎨 (papel A5/A4/16×23/14×21 e margem; fonte, tamanho, cor e alinhamento do texto, do título do capítulo e dos subtítulos) com prévia viva. O que você vê na leitura do Manuscrito é exatamente o que sai no PDF, no DOCX e no ePub. Abre do Manuscrito e do Exportar.

**2.54.0 — Manuscrito com mesa, papel e navegação flutuante.** Sumário e Cenas em painéis flutuantes na leitura; clicar numa cena rola até o ponto exato do texto.

**2.53.x — Prévia do wikilink.** Na leitura, clicar num `[[link]]` abre um modal com o texto daquela ficha/entrada e o botão "Ir e editar"; links dentro da prévia encadeiam.

**2.52.0 — Papel sobre a mesa.** Editor com folha centralizada sobre a mesa texturizada, barras alinhadas, wikilinks discretos, coluna de cenas com cabeçalho e botão ☰ Cenas.

**2.51.0 — Fim do aviso de conflito que travava a escrita.** Gravações serializadas; num conflito real a versão aberta vence e a outra vai para o histórico; aviso flutuante que some sozinho.

**2.50.x — Timeline e RPG.** Timeline volta a carregar no app nativo; marcos de manuscrito no RPG (1k/10k/25k/50k palavras).

Histórico completo em cada [release](https://github.com/mmarroni/lirabook-releases/releases).

## Beta fechado

O Lirabook está em beta com acesso controlado: o app pede, no primeiro uso, o e-mail cadastrado e aprovado. Quer participar? Cadastre-se no site. Encontrou um incômodo? Use o 🚩 dentro do app — ele vira uma issue em [lirabook-feedback](https://github.com/mmarroni/lirabook-feedback/issues).
