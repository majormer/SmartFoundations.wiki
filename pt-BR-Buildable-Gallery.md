[English](Buildable-Gallery) · [Deutsch](de-Buildable-Gallery) · [Español](es-Buildable-Gallery) · [Français](fr-Buildable-Gallery) · [Italiano](it-Buildable-Gallery) · [日本語](ja-Buildable-Gallery) · [한국어](ko-Buildable-Gallery) · [Polski](pl-Buildable-Gallery) · [Português (Brasil)](pt-BR-Buildable-Gallery) · [Русский](ru-Buildable-Gallery) · [Türkçe](tr-Buildable-Gallery) · [简体中文](zh-Hans-Buildable-Gallery) · [繁體中文](zh-Hant-Buildable-Gallery) · [Български](bg-Buildable-Gallery) · [Magyar](hu-Buildable-Gallery) · [Norsk](no-Buildable-Gallery) · [Українська](uk-Buildable-Gallery) · [Tiếng Việt](vi-Buildable-Gallery) · [العربية](ar-Buildable-Gallery) · [فارسی](fa-Buildable-Gallery) · [ไทย](th-Buildable-Gallery)

> As capturas de tela compartilhadas mostram a interface em inglês.

# Galeria de Construções

Estes exemplos focam em construções com comportamento distinto de posicionamento ou de estado selecionado. Fábricas comuns que compartilham os mesmos controles não precisam de um exemplo separado para cada máquina ou nível. Veja [Edifícios Suportados](pt-BR-Supported-Buildings) para o escopo e [Galeria de Recursos](pt-BR-Feature-Gallery) para fluxos de trabalho completos.

## Esteiras verticais

[Grade de Esteiras Verticais](pt-BR-Conveyor-Lift-Grids) repete a altura e direção nativas escolhidas.

![Esteiras verticais mantêm a altura e direção selecionadas na grade.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/lift-grid.png)

Esteiras verticais mantêm a altura e direção selecionadas na grade.

## Suportes de parede

Os suportes de parede nativos de Tubulação e Hipertubo expõem passos de rotação de 45°. O Y da grade segue a rotação do pai selecionado, incluindo trechos verticais. Os eixos do painel permanecem absolutos X/Y/Z; os Controles Relativos ao Jogador mapeiam a roda e as teclas para esses eixos. Veja [Controles](pt-BR-Controls) e [Conexão Automática](pt-BR-Auto-Connect).

![Suportes de parede para Tubulação a 45°, com a tubulação de conexão seguindo sua orientação.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/pipe-wall-rotation.png)

Suportes de parede para Tubulação a 45°, com a tubulação de conexão seguindo sua orientação.

![Suportes de parede para Hipertubo e sua prévia de conexão a 45°.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/hypertube-wall-rotation.png)

Suportes de parede para Hipertubo e sua prévia de conexão a 45°.

## Vigas, Escadas e Plataformas de salto

Selecione primeiro o comprimento, altura ou ângulo de lançamento nativo. As cópias mantêm esse estado escolhido.

![Comprimento de viga selecionado repetido através da grade.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/beam-length.png)

Comprimento de viga selecionado repetido através da grade.

![A altura da escada selecionada é repetida, em vez de ser redefinida para cada cópia.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/ladder-height.png)

A altura da escada selecionada é repetida, em vez de ser redefinida para cada cópia.

![Cópias de Plataforma de salto mantêm o ângulo de lançamento escolhido; a prévia da trajetória permanece visível.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/jump-pad-angle.png)

Cópias de Plataforma de salto mantêm o ângulo de lançamento escolhido; a prévia da trajetória permanece visível.

## Placas

O mesmo arranjo X/Z é visto de frente em ambas as imagens. A alteração dos suportes de Placa muda os suportes nativos aplicáveis sem alterar a grade.

![A mesma grade plana de placas X/Z com os suportes de Placa definidos como Automático.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/sign-supports-auto.png)

A mesma grade plana de placas X/Z com os suportes de Placa definidos como Automático.

![A mesma grade de placas e ponto de vista com os suportes de Placa definidos como Nenhum.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/sign-supports-none.png)

A mesma grade de placas e ponto de vista com os suportes de Placa definidos como Nenhum.

## Pilares nativos

A grade segue a referencial do pilar nativo selecionado. Os eixos do painel são a referencial da construção; o feedback da roda/teclas deve concordar com ela. Conteúdos de Projeto inclinados externamente são um caso à parte.

![Cópias de pilares nativos mantêm o referencial composto selecionado. Isso não é uma afirmação de inclinação longitudinal.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/native-pillar-frame.png)

Cópias de pilares nativos mantêm o referencial composto selecionado. Isso não é uma afirmação de inclinação longitudinal.

## Ventiladores, Exaustores e cantos de telhado

Um ponto de vista elevado torna a geometria do piso e a repetição visíveis. As restrições de montagem nativas permanecem em vigor.

![Uma vista elevada torna visíveis os quatro Ventiladores montados no piso.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/fan-grid.png)

Uma vista elevada torna visíveis os quatro Ventiladores montados no piso.

![Quatro Exaustores nativos vistos de cima ao lado dos controles de posicionamento.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/vent-grid.png)

Quatro Exaustores nativos vistos de cima ao lado dos controles de posicionamento.

![Cantos internos de telhado repetidos com sua forma nativa selecionada.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/roof-corners.png)

Cantos internos de telhado repetidos com sua forma nativa selecionada.

### Ventiladores e exaustores de parede

Primeiro selecione uma montagem válida na parede; depois ajuste a grade e o espaçamento em **K → Escalonamento** ou com a roda do mouse/teclado numérico. O HUD mostra as mesmas quantidades e espaçamentos.

![Duas prévias de Ventilador grande montadas na parede, com 1 m de espaçamento adicional em Y. O Smart! repete a orientação de montagem selecionada.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/fan-wall-grid.png)

Duas prévias de Ventilador grande montadas na parede, com 1 m de espaçamento adicional em Y. O Smart! repete a orientação de montagem selecionada.

![Duas prévias de Exaustor grande montadas na parede, com o mesmo espaçamento de 1 m. As restrições de posicionamento do jogo continuam valendo.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/vent-wall-grid.png)

Duas prévias de Exaustor grande montadas na parede, com o mesmo espaçamento de 1 m. As restrições de posicionamento do jogo continuam valendo.

## Buracos de chão

Posicione um Buraco de chão para esteira vertical em uma superfície válida de fundação e repita-o usando **K → Escalonamento** ou os controles normais de grade. Examine os buracos de cima para visualizar as posições de destino. Isso repete os buracos de chão; não cria uma esteira vertical conectada através deles.

![Duas prévias de Buraco de chão para esteira vertical se repetem sobre a fundação. O HUD mostra uma grade de 2×1×1; os buracos ainda não foram construídos.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/floor-hole-grid.png)

Duas prévias de Buraco de chão para esteira vertical se repetem sobre a fundação. O HUD mostra uma grade de 2×1×1; os buracos ainda não foram construídos.

## Elevador de pessoal

Smart! pode repetir uma nova montagem de Elevador usando sua altura selecionada e disposição das paradas nos andares, para que você não precise configurar cada cópia separadamente. Quando você posteriormente alongar um poço existente construído pelo Smart usando os controles nativos do jogo, ele permanece em seu grupo original de Demolição do Smart, inclusive após salvar e carregar.

As paradas de andar fazem parte da montagem; elas não podem ser escalonadas independentemente. Use os controles nativos para alongar um poço. Regras normais de posicionamento, custos de materiais e requisitos de energia se aplicam.

![Uma prévia de Elevador de pessoal em grade de 2×1×1 repete o conjunto selecionado de 5 m. O painel de escalonamento controla a grade e o espaçamento.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/elevator-selected-height.png)

Uma prévia de Elevador de pessoal em grade de 2×1×1 repete o conjunto selecionado de 5 m. O painel de escalonamento controla a grade e o espaçamento.

## Bombas d'água

Veja [Bombas d'água](pt-BR-Water-Extractors) para escalonamento horizontal, Extensão e Restauração. Cada filho deve passar nas verificações de profundidade da água e terreno; as cópias preservam a geometria conectada capturada.

![Uma prévia horizontal de duas Bombas d'água do Smart ao lado de seus controles de Escalonamento, com a repetição vertical desabilitada.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/water-horizontal-grid.png)

Esta prévia **2×1×1** repete duas Bombas d'água horizontalmente em água real. Ambos os destinos passaram na validação de posicionamento; **Grade Z** e **Espaçamento Z** estão desabilitados. As prévias azuis não estão construídas e nenhum manifold de tubulação é mostrado. O encadeamento de energia está habilitado neste exemplo.

![Duas Bombas d'água repetidas horizontalmente, com ramais curtos de Auto-Connect para uma tubulação compartilhada.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/water-connected-manifold.png)

Duas Bombas d'água repetidas horizontalmente, com ramais curtos de Auto-Connect para uma tubulação compartilhada.

## FICSNATAL

Estas famílias requerem suas receitas sazonais nativas normais. O Smart não torna o evento disponível o ano todo. Os exemplos mostram Doces de Natal, Coroas, Bonecos de Neve, Dispensadores de Neve, Árvores Gigantes e Canhões de Neve; formas nativas selecionadas, custos de materiais e restrições de posicionamento ainda se aplicam.

![Prévias sazonais de Doces de Natal.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/candy-canes.png)

Prévias sazonais de Doces de Natal.

![Prévias de Coroas vistas de cima para que sua geometria de anel seja visível.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/wreath-grid.png)

Prévias de Coroas vistas de cima para que sua geometria de anel seja visível.

![Prévias sazonais de Bonecos de Neve.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/snowmen.png)

Prévias sazonais de Bonecos de Neve.

![Uma vista elevada de prévias sazonais de Dispensadores de Neve.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/snow-dispenser-grid.png)

Uma vista elevada de prévias sazonais de Dispensadores de Neve.

![A árvore sazonal nativa completa. Amarelo é um aviso nativo de espaço livre, não uma variante diferente da árvore.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/giant-tree.png)

A árvore sazonal nativa completa. Amarelo é um aviso nativo de espaço livre, não uma variante diferente da árvore.

![Prévias sazonais de Canhões de Neve.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/snow-cannons.png)

Prévias sazonais de Canhões de Neve.

---

_Última atualização: 2026-10-22 · Smart! v35.0.0 / Smart Camera v2.0.0 (rascunho de lançamento)_

---

<!-- localized-navigation -->

**Smart!**

[Início](pt-BR-Home) · [Início Rápido](pt-BR-Quick-Start) · [Vídeos e Tutoriais](pt-BR-Videos-and-Tutorials) · [Controles](pt-BR-Controls) · [Controle e Steam Deck](pt-BR-Controller-and-Steam-Deck) · [Painel Smart e HUD](pt-BR-Smart-Panel-and-HUD) · [FAQ](pt-BR-FAQ) · [Galeria de Recursos](pt-BR-Feature-Gallery) · [Galeria de Construções](pt-BR-Buildable-Gallery)

**Recursos**

[Assistência Smart](pt-BR-Smart-Assistance) · [Escalonamento de Grade](pt-BR-Grid-Scaling) · [Transformações](pt-BR-Transforms) · [Conexão Automática](pt-BR-Auto-Connect) · [Conexão Automática com Esteira Vertical](pt-BR-Lift-Assisted-Auto-Connect) · [Grades de Esteira Vertical](pt-BR-Conveyor-Lift-Grids) · [Bombas d'água](pt-BR-Water-Extractors) · [Projetos](pt-BR-Blueprints) · [Extensão](pt-BR-Extend) · [Caminhada Smart](pt-BR-Smart-Walking) · [Restauração Smart](pt-BR-Smart-Restore) · [Atualização Smart](pt-BR-Smart-Upgrade) · [Demolição Smart](pt-BR-Smart-Dismantle) · [Smart Camera](pt-BR-Smart-Camera) · [Integração de Câmera para Criadores de Mods](pt-BR-Smart-Camera-Integration)

**Referência**

[Glossário](pt-BR-Glossary) · [Edifícios Suportados](pt-BR-Supported-Buildings) · [Referência de Configurações](pt-BR-Settings-Reference) · [Compatibilidade e Multijogador](pt-BR-Compatibility-and-Multiplayer) · [FAQ](pt-BR-FAQ) · [Histórico e Créditos](pt-BR-History-and-Credits) · [Apoie o Desenvolvimento](pt-BR-Support-Development) · [Solução de Problemas](pt-BR-Troubleshooting) · [Lista de Verificação de Capturas de Tela](pt-BR-Screenshot-Checklist)
