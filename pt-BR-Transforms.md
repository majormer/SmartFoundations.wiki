[English](Transforms) · [Deutsch](de-Transforms) · [Español](es-Transforms) · [Français](fr-Transforms) · [Italiano](it-Transforms) · [日本語](ja-Transforms) · [한국어](ko-Transforms) · [Polski](pl-Transforms) · [Português (Brasil)](pt-BR-Transforms) · [Русский](ru-Transforms) · [Türkçe](tr-Transforms) · [简体中文](zh-Hans-Transforms) · [繁體中文](zh-Hant-Transforms) · [Български](bg-Transforms) · [Magyar](hu-Transforms) · [Norsk](no-Transforms) · [Українська](uk-Transforms) · [Tiếng Việt](vi-Transforms) · [العربية](ar-Transforms) · [فارسی](fa-Transforms) · [ไทย](th-Transforms)

> As capturas de tela compartilhadas mostram a interface em inglês.

# Transformações

As transformações alteram a forma de uma grade escalonada. Elas são o que transformam uma linha ou retângulo simples em algo com lacunas, mudanças de altura, deslocamentos ou arcos.

![Valores de Espaçamento, Degraus e Deslocamento ao lado da grade transformada](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/transforms.png)

## Escolha como ajustar as transformações

Abra **K → Escalonamento → Colocação** para inserir diretamente **Espaçamento (m)**, **Degraus (m)**, **Deslocamento (m)** e **Deslocamento em Z (m)** no Painel Smart. Use a linha **Rotação** abaixo para o ângulo por cópia e seu seletor de progressão X/Y. O Painel mantém os eixos X/Y/Z da grade mesmo com os Controles Relativos ao Jogador ativados.

Alternativamente, use as teclas modificadoras com a roda do mouse ou teclado numérico descritos abaixo. O HUD em tempo de execução mostra a transformação ativa, o eixo alvo e o valor enquanto você o ajusta; não é um painel separado de entrada de valores. Com **Aplicar colocação imediatamente** desativado, as edições de geometria do Painel aguardam **Aplicar**. Aplicar atualiza a prévia; disparar a Ferramenta de Construção FICSIT a constrói.

## Espaçamento

O espaçamento adiciona distância extra entre cada cópia.

Use-o para:

- Linhas de máquinas que precisam de espaço para esteiras.
- Fundações com lacunas deliberadas.
- Layouts de produção mais limpos.

Controles:

- Segure `;`.
- Use `Num 8`, `Num 5` ou a roda do mouse.
- Pressione `Num 0` para alternar entre espaçamento X, Y e Z.

## Degraus

Os degraus elevam ou abaixam cada linha ou coluna.

Use-o para:

- Layouts de fundação em degraus.
- Fábricas em terraços.
- Trabalho com rampas e estruturas decorativas.

Controles:

- Segure `I`.
- Use `Num 8`, `Num 5` ou a roda do mouse.
- Pressione `Num 0` para alternar entre degraus X e Y.

## Deslocamento

Deslocamento desloca linhas ou camadas.

Use-o para:

- Padrões que parecem diagonais.
- Linhas de máquinas deslocadas.
- Layouts de várias camadas inclinados ou angulados.

Controles:

- Segure `Y`.
- Use `Num 8`, `Num 5` ou a roda do mouse.
- Pressione `Num 0` para alternar entre as famílias de deslocamento **Empilhado** e **Plano**; toque novamente em `Y` para mudar a direção dentro de uma família (`Num 9` / `Num 3` vão direto para Empilhado ou Plano).

## Rotação

A Rotação posiciona cópias ao redor de um arco horizontal — cada cópia é girada um pouco mais que a anterior.

Use-o para:

- Paredes curvas.
- Padrões circulares de fundação.
- Arcos decorativos.

Controles:

- Segure `,`.
- Use `Num 8`, `Num 5` ou a roda do mouse para definir o ângulo por cópia.
- Pressione `Num 0` (ou use o **seletor X/Y na linha de Rotação do Painel Smart!**) para escolher ao longo de qual eixo da grade a rotação se acumula:
  - **X** (padrão) — a rotação se acumula ao longo das colunas, fazendo com que a **extensão** curve enquanto se estende.
  - **Y** — a rotação se acumula ao longo das linhas, fazendo com que as **linhas** se espalhem ao redor do eixo vertical.

A Rotação de Grade cria um arco de guinada horizontal; ela não adiciona uma ferramenta de arco vertical. A **rotação de parede** em Suportes de Parede para Tubulação/Hipertubo é um controle separado do jogo base de 45° que gira o próprio suporte, incluindo trechos verticais. Pilares inclinados do jogo base também mantêm a orientação da peça base selecionada quando repetidos.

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
