[English](Controller-and-Steam-Deck) · [Deutsch](de-Controller-and-Steam-Deck) · [Español](es-Controller-and-Steam-Deck) · [Français](fr-Controller-and-Steam-Deck) · [Italiano](it-Controller-and-Steam-Deck) · [日本語](ja-Controller-and-Steam-Deck) · [한국어](ko-Controller-and-Steam-Deck) · [Polski](pl-Controller-and-Steam-Deck) · [Português (Brasil)](pt-BR-Controller-and-Steam-Deck) · [Русский](ru-Controller-and-Steam-Deck) · [Türkçe](tr-Controller-and-Steam-Deck) · [简体中文](zh-Hans-Controller-and-Steam-Deck) · [繁體中文](zh-Hant-Controller-and-Steam-Deck) · [Български](bg-Controller-and-Steam-Deck) · [Magyar](hu-Controller-and-Steam-Deck) · [Norsk](no-Controller-and-Steam-Deck) · [Українська](uk-Controller-and-Steam-Deck) · [Tiếng Việt](vi-Controller-and-Steam-Deck) · [العربية](ar-Controller-and-Steam-Deck) · [فارسی](fa-Controller-and-Steam-Deck) · [ไทย](th-Controller-and-Steam-Deck)

# Controle e Steam Deck (Experimental)

> ⚠️ **Experimental / contribuição da comunidade.** O Smart! foi criado para teclado + mouse e
> não possui *vinculações* oficiais de controle — você mapeia suas teclas com o **Steam Input**
> (o editor de layout de controle por jogo da Steam). A partir da versão **34.2.0**,
> o mod oferece uma configuração feita para controles: **Toque para Alternar Modos de Transformação**
> (veja abaixo), que faz um menu radial do Steam Input controlar os modos do
> Smart! nativamente. Comentários e melhores layouts são muito bem-vindos no canal #help do [Discord](https://discord.gg/SgXY4CwXYw).

## Por que isso funciona sem conflitos

O modo de construção do jogo base Satisfactory usa apenas os **botões frontais, gatilhos, D-pad e analógicos**.
Ele deixa as superfícies mais úteis do Steam Deck **completamente livres**: ambos os **trackpads**, todos os quatro
**botões traseiros** (L4/L5/R4/R5) e o **giroscópio**. Coloque todas as vinculações do Smart! nessas superfícies não utilizadas e
deixe os botões nativos em paz, e o Smart! adiciona **zero conflito** com a construção e o movimento normais.

> Se você vir ações de controle nativas "quebrarem" após configurar isso, quase sempre é
> porque um botão *nativo* foi remapeado no Steam Input — não o mod. Mantenha ABXY / gatilhos / D-pad
> em seus padrões e adicione apenas vinculações do Smart! aos trackpads, botões traseiros e giroscópio.

## A vinculação mais importante: o Painel do Smart

A medida mais eficaz é vincular **um botão ao Painel do Smart** (tecla padrão `K`).
O Painel é um formulário completo na tela que você navega com o analógico + `A`, e ele expõe **todos** os recursos do Smart!
— todos os eixos de escalonamento, espaçamento, degraus, deslocamento, rotação, receita, restauração e alternâncias — com
**nenhuma necessidade de segurar teclas**. Se você não fizer mais nada, isso sozinho torna o Smart! utilizável em um controle.

## Navegação de tarefas do Smart! 35

A mesma vinculação do `K` agora abre a janela compartilhada de Escalonamento / Caminhada / Atualização / Restauração. As tarefas disponíveis dependem do edifício selecionado. Mantenha um mapeamento de ponteiro disponível para abas de tarefas, controles numéricos e os pequenos botões de ajuda. Vincule `F8` se quiser o editor de layout do HUD/Câmera. Essas adições não substituem seu layout existente do Steam Input; o uso de controle permanece experimental.

## Layout recomendado para Steam Deck

| Superfície | Vinculação do Smart! |
|---|---|
| **R5** (pá traseira) | **Painel Smart** — teclado `K` (acesso total aos recursos) |
| **L4** (segurar) | Modificador do eixo X — segure a tecla `X` |
| **L5** (segurar) | Modificador do eixo Y — segure a tecla `Z` |
| **L4 + L5** (segurar ambos) | Eixo Z — `X`+`Z` juntos |
| **R4** (segurar) | Demolição em massa — segure `Left Ctrl` |
| **Trackpad direito — deslizar** | Emulação da roda do mouse → ajusta o eixo selecionado / modo ativo (e rotação padrão quando nenhum modo está ativo) |
| **Trackpad esquerdo — radial** | O teclado numérico: `Num 8`/`Num 5` (X ±), `Num 6`/`Num 4` (Y ±), `Num 9`/`Num 3` (Z ±), `Num 0` (ciclar eixo), `Num 1` (alternar setas) |
| **Trackpad direito — clique** | Radial "Modos Smart": `;` `I` `Y` `,` `U` — ative **Tocar para Alternar Modos de Transformação** e cada seleção fixa seu modo (veja abaixo) |
| **Giroscópio** *(opcional)* | Mira do mouse para apontamento fino da Ferramenta de Construção |

Com apenas as pás + dois trackpads, você obtém: todo o escalonamento discreto (radial do pad esquerdo), escalonamento
contínuo (pá + roda do pad direito), ciclagem de eixo, alternância de setas, demolição em massa e — via o Painel
em R5 — literalmente tudo o mais. Os controles padrão de movimento/construção permanecem nos botões normais.

## Configuração passo a passo (Steam Input)

1. No Steam, selecione Satisfactory → **⚙ (Configurações do Controle)** → **Editar Layout**.
2. Comece pelo modelo integrado **Gamepad** para preservar os controles de construção padrão.
3. Ative os **Botões de Pegada Traseiros** para o conjunto de ações de construção.
4. Atribua as pás: **R5** → `K`; **L4** → `X` (segurar); **L5** → `Z` (segurar); **R4** → `Left Ctrl`
   (segurar). (L4 + L5 pressionados juntos enviam naturalmente `X`+`Z` = o eixo Z.)
5. **Trackpad esquerdo** → adicione um **Menu Radial**, 8 itens, vinculados a `Num 8`, `Num 5`, `Num 6`, `Num 4`,
   `Num 9`, `Num 3`, `Num 0`, `Num 1`. Rotule-os como X+, X−, Y+, Y−, Z+, Z−, Ciclar Eixo, Setas.
6. **Trackpad direito** → defina o comportamento de **toque** como **Roda do Mouse** (isso controla o escalonamento ao vivo e
   alterações de valor). Opcionalmente, defina o comportamento de **clique** como um segundo radial para modos (veja abaixo).
7. *(Opcional)* Defina o **Giroscópio** como "Como Mouse", ativado por um botão ou toque no trackpad, para mira fina.
8. **Salve** e, se desejar, **Exporte/Publique** como um layout da comunidade para que outros possam baixá-lo.

## Modos de transformação em um controle: Tocar para Alternar

Os **modos** de transformação do Smart! — Espaçamento (`;`), Degraus (`I`), Deslocamento (`Y`), Rotação (`,`),
Receita (`U` em uma fábrica) — normalmente são ativados **mantendo pressionado**: você segura a tecla enquanto rola.
Uma seleção radial do Steam Input é um *toque* momentâneo, então um radial não pode segurar uma tecla por você. É para isso
que serve a configuração **Tocar para Alternar Modos de Transformação** *(Mods → Smart! →
Comportamento de Construção, desativado por padrão; adicionado na 34.2.0 —
[issue #482](https://github.com/majormer/SmartFoundations/issues/482))*.

Com a configuração **ativada**:

- **Toque uma tecla de modo uma vez** → o modo é ativado e permanece ativado. Role o trackpad direito
  (roda do mouse) para ajustar; o `Num 0` do radial do teclado numérico ainda cicla o eixo/alvo do modo.
- **Toque a mesma tecla novamente** → o modo é desativado e o holograma é liberado.
- **Toque uma tecla de modo diferente** → ele **alterna** diretamente entre os modos — exatamente o que um radial
  "Modos Smart" deseja. Um radial com `;` `I` `Y` `,` `U` oferece toda a superfície modal, toque por toque.
- O HUD mostra o modo ativo da mesma forma que faz para uma tecla pressionada, então você sempre vê o que
  uma rolagem alterará.

Coisas que sempre liberam um modo fixado (para que você não fique preso em um): guardar a Ferramenta de Construção,
 sair do modo de construção, mudar para um **edifício diferente** ou abrir qualquer painel do Smart!.
Colocar um edifício e continuar com o *mesmo* edifício mantém o modo ativado — assim como segurar
a tecla durante a colocação faria.

Alguns limites a conhecer:

- `U` fixa apenas em **fábricas** (Modo Receita). Em divisores/unificadores, junções, suportes e
  postes de energia, `U` abre o assistente de configurações de Conexão Automática e permanece com ativação por
  pressão contínua — vincule-o a uma pá que você possa segurar se usar muito essa superfície (ou use o Painel Smart, que cobre tudo).
- Com a configuração **desativada**, tudo se comporta exatamente como sempre se comportou — pressões contínuas, mais o
  gesto rápido de tocar novamente em uma tecla pressionada que cicla o alvo. (No modo tocar-para-alternar, tocar novamente sai
  do modo em vez disso; use `Num 0` no radial do pad esquerdo para ciclar alvos.)
- **Se algo parecer errado, basta desativar a configuração** — ela é totalmente autossuficiente, e o
  comportamento clássico de pressão contínua retorna instantaneamente. Depois, por favor, nos diga no #help o que aconteceu.

O **Painel Smart** (R5 → `K`) permanece como a alternativa sem configuração: todos os modos e valores em um
formulário, sem segurar, sem fixar, funciona independentemente desta configuração.

## Variante do Steam Controller (original)

O Steam Controller original possui apenas **duas** alavancas de aderência, um analógico e dois trackpads (o esquerdo
clicável), então ele depende mais do Painel:

- **Aderência esquerda** → `X` (modificador de eixo) • **Aderência direita** → `K` (Painel Smart)
- **Trackpad esquerdo (clique radial)** → radial dos números do teclado numérico (como acima)
- **Trackpad direito** → roda do mouse (ajuste ao vivo) — já é o pad de "mouse"
- Use uma **Mudança de Modo** (segure a aderência esquerda) para expor um
  segundo radial para as teclas de modo + `Left Ctrl` desmontar

## Peculiaridades conhecidas

- **Os prompts de entrada podem piscar** entre ícones de controle e teclado/mouse: as vinculações do Smart! são
teclas de teclado enviadas pelo Steam Input, então o Satisfactory vê uma entrada "mista". Apenas cosmético.
- **A rolagem do trackpad pode parecer instável** (inversões para cima/baixo) dependendo das suas configurações de Roda do Mouse —
tente diminuir a sensibilidade da roda ou mudar o pad para uma *região* de rolagem em vez de
deslizar. Uma alternativa de deslize direcional está sendo considerada.
- Encontrou algo mais? Conte para nós em #help — esta página evolui com seus relatórios.

## Créditos

A comunidade foi pioneira nisso — grandes agradecimentos a **BartekS**, cujo layout Steam `Smart! combos` e
experimentações moldaram o mapeamento acima, e a **The teacher** por incentivar o uso do Deck em
fábricas grandes. Se você criar um layout melhor, compartilhe-o em #help.

---

_Última atualização: 2026-10-20 · Smart! v35.0.0 / Smart Camera v2.0.0 (rascunho de lançamento)_

---

<!-- localized-navigation -->

**Smart!**

[Início](pt-BR-Home) · [Início Rápido](pt-BR-Quick-Start) · [Vídeos e Tutoriais](pt-BR-Videos-and-Tutorials) · [Controles](pt-BR-Controls) · [Controle e Steam Deck](pt-BR-Controller-and-Steam-Deck) · [Painel Smart e HUD](pt-BR-Smart-Panel-and-HUD) · [FAQ](pt-BR-FAQ) · [Galeria de Recursos](pt-BR-Feature-Gallery) · [Galeria de Construções](pt-BR-Buildable-Gallery)

**Recursos**

[Assistência Smart](pt-BR-Smart-Assistance) · [Escalonamento de Grade](pt-BR-Grid-Scaling) · [Transformações](pt-BR-Transforms) · [Conexão Automática](pt-BR-Auto-Connect) · [Conexão Automática com Esteira Vertical](pt-BR-Lift-Assisted-Auto-Connect) · [Grades de Esteira Vertical](pt-BR-Conveyor-Lift-Grids) · [Bombas d'água](pt-BR-Water-Extractors) · [Projetos](pt-BR-Blueprints) · [Extensão](pt-BR-Extend) · [Caminhada Smart](pt-BR-Smart-Walking) · [Restauração Smart](pt-BR-Smart-Restore) · [Atualização Smart](pt-BR-Smart-Upgrade) · [Demolição Smart](pt-BR-Smart-Dismantle) · [Smart Camera](pt-BR-Smart-Camera) · [Integração de Câmera para Criadores de Mods](pt-BR-Smart-Camera-Integration)

**Referência**

[Glossário](pt-BR-Glossary) · [Edifícios Suportados](pt-BR-Supported-Buildings) · [Referência de Configurações](pt-BR-Settings-Reference) · [Compatibilidade e Multijogador](pt-BR-Compatibility-and-Multiplayer) · [FAQ](pt-BR-FAQ) · [Histórico e Créditos](pt-BR-History-and-Credits) · [Apoie o Desenvolvimento](pt-BR-Support-Development) · [Solução de Problemas](pt-BR-Troubleshooting) · [Lista de Verificação de Capturas de Tela](pt-BR-Screenshot-Checklist)
