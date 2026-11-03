[English](Extend) · [Deutsch](de-Extend) · [Español](es-Extend) · [Français](fr-Extend) · [Italiano](it-Extend) · [日本語](ja-Extend) · [한국어](ko-Extend) · [Polski](pl-Extend) · [Português (Brasil)](pt-BR-Extend) · [Русский](ru-Extend) · [Türkçe](tr-Extend) · [简体中文](zh-Hans-Extend) · [繁體中文](zh-Hant-Extend) · [Български](bg-Extend) · [Magyar](hu-Extend) · [Norsk](no-Extend) · [Українська](uk-Extend) · [Tiếng Việt](vi-Extend) · [العربية](ar-Extend) · [فارسی](fa-Extend) · [ไทย](th-Extend)

> As capturas de tela compartilhadas mostram a interface em inglês.

# Extensão

A Extensão serve para copiar algo que já funciona.

Em vez de construir outra linha vazia, você mira em um módulo de fábrica existente e o Smart! pré-visualiza a próxima cópia desse módulo.

## Quando usar a Extensão

Use a Extensão quando você já construiu:

- Um Construtor com esteiras e energia.
- Um segmento de linha de Fornalha.
- Um módulo de manifold.
- Um bloco de produção conectado por tubulação.

Em seguida, deixe o Smart! continuar o padrão.

## Uso básico

1. Construa um módulo funcional manualmente e equipe o mesmo tipo de edifício na Ferramenta de Construção FICSIT.
2. Abra **K → Extensão** e pressione **Selecionar Fonte**.
3. Clique no edifício de fonte existente no mundo fora do Painel. Fontes compatíveis são destacadas durante a seleção. **Esc** cancela a seleção; cliques dentro do Painel permanecem na interface.
4. Verifique o nome da fonte, os objetos associados capturados e as contagens de repetição. Use **Alterar Direção** e os controles de posicionamento para moldar a prévia.
5. Feche o Painel, inspecione as cópias propostas e os custos de materiais, depois dispare a Ferramenta de Construção FICSIT para construir normalmente.

Selecionar uma fonte não constrói nada. Um clique sem alvo mantém a prévia anterior. Substituir uma fonte ou um posicionamento não construído não trivial pede confirmação antes de descartá-lo. A fonte selecionada permanece fixada para inspeção até que o posicionamento seja cancelado, construído ou a receita mude.

**Atalho ao passar o mouse:** com o edifício correspondente selecionado, mire diretamente em uma fonte existente para acionar a Extensão automaticamente. O HUD identifica a fonte e mostra a tecla atual do Painel para **Extensão**. Você pode continuar usando este atalho sem abrir a aba.

A aba é oferecida para edifícios de fábrica compatíveis e Bombas d'água. Se estiver indisponível, equipe primeiro o edifício de fonte correspondente.

![A aba de Extensão identifica sua fonte selecionada e objetos associados capturados ao lado dos controles de posicionamento compartilhados.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/extend-panel.png)

A aba **Extensão** mostra a Fornalha selecionada e seus objetos associados capturados. **Selecionar Fonte** escolhe outro edifício correspondente; **Alterar Direção** muda o lado da continuação. Os controles de grade e transformação existentes moldam as cópias propostas. A fonte sólida permanece no lugar.

## Exemplo de Extensão regular

![Um módulo de Extensão ativo ao lado de sua fonte de Fornalha existente, com esteiras e suportes de esteira copiados.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/extend-regular.png)

A Fornalha sólida é a fonte existente. A Fornalha ciano, as esteiras e os suportes são a cópia proposta; o HUD lê **Extensão 1×1**. Esta é uma prévia não construída.

## Alterando a direção

Quando a Extensão está ativa, a roda do mouse alterna a direção da extensão enquanto nenhuma outra tecla de modo do Smart estiver pressionada.

## Controles de painel, roda e teclado

Inicie explicitamente através de **K → Extensão → Selecionar Fonte**, ou use o atalho ao passar o mouse. A aba de Extensão reutiliza os controles de posicionamento para contagens de grade, espaçamento e transformações suportadas. Você também pode usar os mesmos controles de roda/teclado numérico do [Escalonamento de Grade](pt-BR-Grid-Scaling). Sem um modificador pressionado, a roda seleciona a direção da Extensão. O HUD em tempo de execução identifica o roteamento/linhas e o ajuste ativo para que você possa verificar o que mudará antes de construir.

## Extensão escalonada

A Extensão escalonada combina a Extensão com controles de grade. Use-a quando quiser várias cópias ou várias linhas do mesmo módulo.

Use X para a sequência, Y para linhas adicionais e **Z para camadas verticais**. O espaçamento Z ajusta a distância entre os andares. Cada andar repete a fábrica horizontal e o layout de logística capturados; o Smart! não conecta automaticamente esteiras ou tubos entre os andares.

Espaçamento, degraus e rotação horizontal podem moldar o resultado. Verifique cada camada antes de construir.

### Exemplo de Extensão escalonada

![Três módulos de Extensão escalonada ativos ao lado da mesma fonte de Fornalha existente.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/extend-scaled.png)

A mesma fonte agora produz três cópias de módulos ciano, incluindo suas rotas de esteira e suportes. O HUD lê **Extensão 3×1** e os custos de materiais crescem com as cópias. A fonte sólida permanece no lugar.

## Bombas d'água

As [Bombas d'água](pt-BR-Water-Extractors) suportam Extensão e Restauração horizontais. Cada elemento filho deve passar pelas mesmas verificações de profundidade da água e terreno usadas pelo escalonamento. Isso não habilita grades verticais de Bombas d'água ou posicionamento livre de outros extratores de recursos.

## O que a Extensão copia

Dependendo do módulo de fonte e do suporte atual, a Extensão pode copiar:

- Edifícios.
- Esteiras e esteiras verticais.
- Divisores e unificadores.
- Tubos e junções.
- Suportes de piso, empilháveis, de parede e de teto de Esteira associados, e suportes de piso, empilháveis e de parede de Tubulação.
- Receitas.
- Conexões de energia.

Sempre verifique a prévia antes de construir. Apenas partes conectadas suportadas são copiadas; objetos próximos não fazem parte automaticamente do módulo. As cópias mantêm as poses de suporte capturadas e as configurações selecionadas.

Receitas copiadas, Estilhaços de energia e Laços de Somer usam o inventário do jogador que está posicionando. Itens já instalados são mantidos; ficar sem estilhaços ou laços pode deixar uma máquina copiada com menos itens instalados.

Em um servidor de escuta, a Extensão ou Restauração de um cliente mantém suas configurações e estado de construção separados da prévia selecionada pelo host. Ambos os jogadores devem usar a mesma versão do Smart!.

## Curvas e operações incompletas

Uma Extensão curva não pode colocar um módulo de volta na fonte ou em uma cópia anterior. Se o HUD relatar uma sobreposição com uma cópia anterior, reduza a contagem ou altere a rotação, o espaçamento ou os Degraus. Essa verificação impede a colocação repetida de módulos; não é um detector geral de colisões.

As cópias não duplicam a carga das esteiras existentes. Inspecione os materiais cotados e as conexões resultantes. Se uma operação relatar operação incompleta, verifique o mundo antes de repeti-la; uma parte já concluída pode permanecer.

## Verifique o layout capturado

A Extensão preserva as formas das rotas capturadas. Inspecione o módulo conectado completo, bem como o corpo da máquina, antes de repeti-lo: tubos ou esteiras de origem longos podem cruzar cópias vizinhas quando o intervalo de repetição é muito pequeno para esse layout.

Veja a [Galeria de Recursos](pt-BR-Feature-Gallery) para exemplos de layouts de fábrica conectados.

---

_Última atualização: 2026-11-02 · Smart! v35.1.0 / Smart Camera v2.0.0_

---

<!-- localized-navigation -->

**Smart!**

[Início](pt-BR-Home) · [Início Rápido](pt-BR-Quick-Start) · [Vídeos e Tutoriais](pt-BR-Videos-and-Tutorials) · [Controles](pt-BR-Controls) · [Controle e Steam Deck](pt-BR-Controller-and-Steam-Deck) · [Painel Smart e HUD](pt-BR-Smart-Panel-and-HUD) · [FAQ](pt-BR-FAQ) · [Galeria de Recursos](pt-BR-Feature-Gallery) · [Galeria de Construções](pt-BR-Buildable-Gallery)

**Recursos**

[Assistência Smart](pt-BR-Smart-Assistance) · [Escalonamento de Grade](pt-BR-Grid-Scaling) · [Transformações](pt-BR-Transforms) · [Conexão Automática](pt-BR-Auto-Connect) · [Conexão Automática com Esteira Vertical](pt-BR-Lift-Assisted-Auto-Connect) · [Grades de Esteira Vertical](pt-BR-Conveyor-Lift-Grids) · [Bombas d'água](pt-BR-Water-Extractors) · [Projetos](pt-BR-Blueprints) · [Extensão](pt-BR-Extend) · [Caminhada Smart](pt-BR-Smart-Walking) · [Restauração Smart](pt-BR-Smart-Restore) · [Atualização Smart](pt-BR-Smart-Upgrade) · [Demolição Smart](pt-BR-Smart-Dismantle) · [Smart Camera](pt-BR-Smart-Camera) · [Integração de Câmera para Criadores de Mods](pt-BR-Smart-Camera-Integration)

**Referência**

[Glossário](pt-BR-Glossary) · [Edifícios Suportados](pt-BR-Supported-Buildings) · [Referência de Configurações](pt-BR-Settings-Reference) · [Compatibilidade e Multijogador](pt-BR-Compatibility-and-Multiplayer) · [FAQ](pt-BR-FAQ) · [Histórico e Créditos](pt-BR-History-and-Credits) · [Apoie o Desenvolvimento](pt-BR-Support-Development) · [Solução de Problemas](pt-BR-Troubleshooting) · [Lista de Verificação de Capturas de Tela](pt-BR-Screenshot-Checklist)
