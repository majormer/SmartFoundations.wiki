[English](Blueprints) · [Deutsch](de-Blueprints) · [Español](es-Blueprints) · [Français](fr-Blueprints) · [Italiano](it-Blueprints) · [日本語](ja-Blueprints) · [한국어](ko-Blueprints) · [Polski](pl-Blueprints) · [Português (Brasil)](pt-BR-Blueprints) · [Русский](ru-Blueprints) · [Türkçe](tr-Blueprints) · [简体中文](zh-Hans-Blueprints) · [繁體中文](zh-Hant-Blueprints) · [Български](bg-Blueprints) · [Magyar](hu-Blueprints) · [Norsk](no-Blueprints) · [Українська](uk-Blueprints) · [Tiếng Việt](vi-Blueprints) · [العربية](ar-Blueprints) · [فارسی](fa-Blueprints) · [ไทย](th-Blueprints)

> As capturas de tela compartilhadas mostram a interface em inglês.

# Projetos Smart!

Repita um Projeto salvo em uma grade Smart e conecte extremidades compatíveis entre cópias vizinhas. Cada cópia permanece um Projeto nativo separado; Smart adiciona as conexões entre elas ao custo de construção normal.

## Projete as conexões que você pretende

Deixe **pontas abertas** nas bordas que deseja conectar: extremidades de esteira, tubulação, Hipertubo ou trilho, ou extremidades de Caminho de Veículo direcionadas. Uma porta de máquina ou distribuidor por si só não é uma solicitação para conectar todas as portas correspondentes próximas. Preserve extremidades claras e compatíveis e verifique a prévia.

1. Salve o módulo repetível no Criador de Projetos nativo.
2. Selecione esse Projeto na Ferramenta de Construção FICSIT.
3. Aumente a grade e ajuste o espaçamento.
4. Inspecione as prévias das junções e o custo total de materiais, então construa.

## Junções suportadas

| Família | O que verificar |
|---|---|
| Esteiras | Pontas abertas compatíveis e fluxo de itens; limites nativos de extensão, curva e inclinação |
| Tubulações | Extremidades abertas correspondentes; roteamento nativo e limites de comprimento |
| Hipertubos | Extremidades abertas compatíveis; uma rota contínua e entrada alimentada para viagem |
| Trilhos de trem | Extremidades livres correspondentes; curvas válidas nativamente com limite de spline completa de 100 m |
| Caminhos de Veículo | Extremidades livres direcionadas compatíveis; preserve a direção de viagem e a validade nativa do caminho |
| Energia | Soquetes elegíveis correspondentes com capacidade; ative também a Auto-Conexão de Energia |

As conexões podem unir fileiras e colunas vizinhas. Extremidades verticais de tubulação/Hipertubo podem unir cópias empilhadas compatíveis. As conexões internas existentes são preservadas; extremidades ocupadas, ambíguas ou inválidas não dão permissão para inventar uma rota.

## Empilhe Projetos usando pontas de esteira vertical

Sem pontas de esteira vertical abertas elegíveis, as cópias empilhadas usam o **espaçamento Z** padrão configurado.

Com pontas de esteira vertical, Smart procura extremidades de esteira vertical não resolvidas compatíveis voltadas em direções opostas com fluxo de esteira compatível. Ele tenta alinhar cópias empilhadas usando **um espaçamento Z compartilhado para toda a grade**. Uma esteira de conexão pode ter uma leve inclinação quando as regras nativas da esteira permitirem; as extremidades não precisam formar uma linha reta perfeitamente nivelada.

Este não é um deslocamento Z separado para cada faixa, e não conecta todas as portas de máquina. Pontas conflitantes ou ambíguas não podem definir várias alturas de camada diferentes. Verifique o espaçamento selecionado e a prévia da junção em vez de assumir que todas as pontas podem ser unidas. A colocação da esteira vertical, inclinação da esteira, comprimento, desbloqueios e materiais mantêm as restrições nativas.

## Espaçamento e configurações

Em **Comportamento do Edifício**, defina valores separados de **Espaçamento Padrão X/Y/Z do Projeto (m)**. Os padrões são 1 m; 0 permite encaixe sem folgas. O espaçamento atual do Painel substitui os padrões para a sessão do Projeto; mudar o Projeto ou guardar a ferramenta restaura os padrões configurados. O alinhamento de pontas de esteira vertical pode determinar um intervalo Z compartilhado para layouts empilhados elegíveis conforme descrito acima.

**Auto-Conexão de Junção de Projeto** é independente da Auto-Conexão comum de Esteira/Tubulação próxima. Junções de energia exigem adicionalmente **Auto-Conexão de Energia**. Cabos internos contam para a capacidade do soquete, e cada face do conector de parede tem seus próprios slots. Circuitos internos separados permanecem separados.

## Propriedade, limites e multijogador

Cada cópia permanece independentemente desmontável. Dentro de um Criador nativo, a construção Smart permitida pertence a esse Criador; Smart não concede permissão para colocar um edifício que o Criador rejeita.

O **Limite de segurança de posicionamento de projetos** em Comportamento de Construção está habilitado por padrão. Para um cliente multijogador remoto, ele bloqueia uma grade de Projetos estimada em mais de 2.000 edifícios, contando o original e todas as cópias. Você pode desabilitar essa configuração ao vivo para tentar uma colocação maior, com risco aumentado de travamento, desconexão e falha. As verificações normais de materiais, colocação e carga útil de construção ainda se aplicam. Construa em seções menores se uma colocação for recusada.

O multijogador usa validação autoritativa e custos normais. Uma extremidade alterada ou recursos insuficientes podem invalidar uma prévia previamente válida. Veja [Auto-Conexão](pt-BR-Auto-Connect) e [Compatibilidade e Multijogador](pt-BR-Compatibility-and-Multiplayer).

## Exemplo de pontas de esteira vertical empilhadas


![Dois andares de fábrica feitos com projetos, cada um com um Construtor e esteiras verticais externas. O Smart! liga a esteira vertical de saída do andar inferior à de entrada do andar superior.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/blueprint-factory-floors.png)

Dois andares de fábrica feitos com projetos, cada um com um Construtor e esteiras verticais externas. O Smart! liga a esteira vertical de saída do andar inferior à de entrada do andar superior.

Posicione as esteiras verticais fora do andar da fábrica para que suas colunas e carcaças não atravessem os edifícios repetidos. Deixe pontas de entrada e saída compatíveis abertas nos limites dos andares. O Smart! pode usar essas pontas para escolher um espaçamento comum entre os andares e conectar as cópias. Esta imagem demonstra a disposição das conexões; as receitas de produção e a energia ainda precisam ser configuradas.

## Conexões entre projetos de Trilho e Trajeto do veículo

![Em primeiro plano, o Smart! une dois módulos de projeto de Trilho com o segmento central. As duas extremidades externas e as duas junções estão visíveis.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/blueprint-rail-seam.png)

Em primeiro plano, o Smart! une dois módulos de projeto de Trilho com o segmento central. As duas extremidades externas e as duas junções estão visíveis.

Deixe uma extremidade livre de Trilho em cada limite planejado. O trilho de conexão deve respeitar os limites de curva e comprimento do jogo. O alinhamento visual não basta: verifique se a prévia realmente conecta as duas extremidades.

![Trechos direcionados de Trajeto do veículo conectam cópias vizinhas de projetos. As setas mostram os sentidos opostos de circulação das duas faixas paralelas.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/blueprint-vehicle-seam.png)

Trechos direcionados de Trajeto do veículo conectam cópias vizinhas de projetos. As setas mostram os sentidos opostos de circulação das duas faixas paralelas.

Selecione um Trajeto do veículo para construir e visualizar suas setas de direção. Conecte uma ponta de saída a uma ponta de chegada compatível; a proximidade por si só não cria uma rota direcionada. Aqui, as cores mostram os trechos de trajeto na ferramenta de construção, não um novo percurso de Caminhada. Este detalhe destaca as junções entre as cópias.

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
