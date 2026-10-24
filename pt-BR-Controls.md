[English](Controls) · [Deutsch](de-Controls) · [Español](es-Controls) · [Français](fr-Controls) · [Italiano](it-Controls) · [日本語](ja-Controls) · [한국어](ko-Controls) · [Polski](pl-Controls) · [Português (Brasil)](pt-BR-Controls) · [Русский](ru-Controls) · [Türkçe](tr-Controls) · [简体中文](zh-Hans-Controls) · [繁體中文](zh-Hant-Controls) · [Български](bg-Controls) · [Magyar](hu-Controls) · [Norsk](no-Controls) · [Українська](uk-Controls) · [Tiếng Việt](vi-Controls) · [العربية](ar-Controls) · [فارسی](fa-Controls) · [ไทย](th-Controls)

> As capturas de tela compartilhadas mostram a interface em inglês.

# Controles

Os controles do Smart! estão disponíveis em **Opções > Vinculações de Teclas > "Controles do Mod Smart!"**, então você pode reatribuí-los. (As teclas do Smart! Camera estão na seção adjacente **"Controles do Smart! Camera"**.)

## Escolha um método de controle

| Recurso | Painel Smart | Controles e feedback no mundo |
|---|---|---|
| Grade e transformações | **K → Escalonamento**: contagens diretas, espaçamento, degraus, deslocamento e rotação | Modificador + roda ou teclado numérico; o HUD mostra o alvo e o valor atuais |
| Conexão Automática | Seção de conexão aplicável; `U` abre as configurações de conexão em construções compatíveis | Rotas geradas e setas de fluxo aparecem na prévia; disparar a Ferramenta de Construção normalmente os constrói |
| Extensão | **K → Extensão → Selecionar Fonte**; resumo da fonte, direção e controles de posicionamento | Passar o mouse sobre a fonte correspondente permanece como atalho; a roda sem modificadores alterna a direção; os controles de escalonamento repetem o módulo |
| Caminhada | **K → Caminhada**: controles de segmento, rota e conexão | Dirija usando os controles de Caminhada documentados; o HUD reporta o segmento e a rota ativos |
| Atualização | **K → Atualização**: Raio/Rede, alvo, escanear, níveis e revisão de materiais | O **Selecionar Alvo** da Rede aceita temporariamente um clique no mundo; o HUD não é um formulário de atualização |
| Restaurar | **K → Restaurar**: Presets de Grade e Módulos | Após carregar, ajuste a prévia com os controles de escalonamento; `U` + `Num 9/3` alterna entre restaurações recentes |
| Layout HUD/Câmera | `F8` abre a edição do layout | Arraste/redimensione enquanto desbloqueado; **Concluído / Bloquear** confirma; o modo/zoom da Câmera também tem suas próprias teclas |

Apenas os controles aplicáveis à construção selecionada são oferecidos. O HUD é feedback ao vivo, não outro painel de entrada direta. Os padrões abaixo podem ser reatribuídos; veja a página de cada recurso para seu fluxo de trabalho e restrições.

![O painel de escalonamento oferece valores diretos de posicionamento ao lado da prévia no mundo.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/scaling.png)

O painel permite inserir valores diretamente; os controles da roda do mouse e do teclado ajustam o mesmo posicionamento, com informações no HUD.

## Teclas Padrão

| Tecla | O que ela faz |
|-----|--------------|
| `K` | Abrir ou fechar a janela compartilhada de Escalonamento / Extensão / Caminhada / Atualização / Restaurar |
| `F8` | Edita o layout do HUD; com o Smart Camera instalado, edita os layouts do HUD e da câmera juntos |
| `Num Decimal` | Alterna a assistência de construção Smart para esta sessão |
| `Num 8` | Aumenta o valor ativo |
| `Num 5` | Diminui o valor ativo |
| `Num 6` | Aumenta a contagem da grade Y |
| `Num 4` | Diminui a contagem da grade Y |
| `Num 9` | Aumenta a contagem da grade Z |
| `Num 3` | Diminui a contagem da grade Z |
| `X` | Segure para ajustar X com os controles compartilhados ou a roda do mouse |
| `Z` | Segure para ajustar Y com os controles compartilhados ou a roda do mouse |
| `X + Z` | Segure ambos para ajustar Z com os controles compartilhados ou a roda do mouse |
| `;` | Segure o modo Espaçamento |
| `I` | Segure o modo Degraus |
| `Y` | Segure o modo Deslocamento |
| `,` | Segure o modo Rotação |
| `Num 0` | Alterna o eixo do modo ativo |
| `U` | Seleção de receita em edifícios de produção; configurações de conexão ou suportes de placa em construções compatíveis |
| `Num 1` | Alterna as setas de direção |
| `Mouse Wheel` | Ajusta o modo Smart ativo, ou gira nativamente quando nenhum modo Smart está ativo |

## Desativar Temporariamente o Smart

Pressione **Num Decimal** para alternar a assistência de construção Smart para sua sessão atual. Desativar cancela a prévia Smart ativa. Selecione uma receita novamente para colocar normalmente, incluindo projetos nativos muito grandes para um posicionamento Smart. Pressione a mesma tecla para reativar a assistência.

Suas configurações salvas do mod permanecem intactas. A escolha sobrevive a mudanças de receita e ao guardar o item, e cada jogador em multijogador controla sua própria assistência. Reatribua **Alternar Smart (Sessão)** nas Opções se seu teclado não tiver teclado numérico. Isso é separado do atalho de toque duplo em Num 0 abaixo.

Veja [Smart Assistance](pt-BR-Smart-Assistance) para o fluxo de trabalho completo.

## Escalonamento Básico

Quando você está apenas escalonando uma grade:

- `Num 8` / `Num 5` altera X.
- `Num 6` / `Num 4` altera Y.
- `Num 9` / `Num 3` altera Z.

Para escalonamento com a roda do mouse, segure `X`, `Z` ou ambos.

## Teclas de Modo

Algumas teclas são mantidas pressionadas para alterar temporariamente o que os controles de aumento/diminuição fazem.

| Segurar | Modo | Use para |
|------|------|------------|
| `;` | Espaçamento | Adicionar ou remover lacunas |
| `I` | Degraus | Elevar cada linha ou coluna |
| `Y` | Deslocamento | Deslocar linhas ou camadas |
| `,` | Rotação | Criar um arco horizontal |
| `U` | Receita | Escolher ou limpar uma receita |

Enquanto segura um desses modos, use `Num 8`, `Num 5` ou a roda do mouse para ajustar o valor. Pressione `Num 0` — ou toque rapidamente **novamente na tecla de modo que você está segurando** — para alternar qual eixo o modo está editando, sem precisar alcançar o teclado numérico.

## Deslocamento: Empilhado e Plano

O Deslocamento tem quatro padrões, agrupados em duas famílias:

- **Empilhado** — uma pilha vertical que se inclina conforme sobe.
- **Plano** — uma linha que desvia lateralmente conforme avança.

`Num 0` alterna entre Empilhado e Plano, tocar novamente na tecla de Deslocamento (`Y`) altera a direção dentro da família, e `Num 9` / `Num 3` pulam diretamente para Empilhado ou Plano.

## Controles Relativos ao Jogador (opcional)

Ative **Controles Relativos ao Jogador** nas configurações do mod (Comportamento de Construção) e a construção seguirá a direção para onde você está olhando, em vez de eixos fixos da bússola:

- A **roda do mouse** aumenta a construção na direção para onde você está olhando.
- O teclado numérico se torna uma **bússola**: `Num 8` / `Num 5` para longe e em sua direção, `Num 6` / `Num 4` para sua direita e esquerda, `Num 9` / `Num 3` para cima e para baixo.
- Enquanto você segura um modo de transformação, o HUD indica o que a roda está controlando — **Frente**, **Lateral** ou **Vertical** — e um toque rápido na tecla de modo alterna entre eles.

Está desativado por padrão, então seus controles clássicos permanecem inalterados até você ativá-lo. O Painel Smart sempre permanece em X/Y/Z fixos.

## Suportes rotacionados e controles de rota

Para trechos verticais de Tubulação/Hipertubo na parede com Relativo ao Jogador ativado, **X+Z + roda** escala verticalmente e **Z + roda** escala lateralmente. O Painel continua expondo X/Y/Z do edifício; setas mostram as direções rotacionadas. Os controles nativos de pilares seguem de forma semelhante o referencial inclinado aceito.

A Caminhada usa controles relativos ao segmento para avanço, faixas, níveis, curvas, subida e deslocamento. Relativo ao Jogador não remapeia esses significados de rota. Inicie ou retome um barramento de conduítes equipando seu **suporte empilhável correspondente**, não a receita do tubo/esteira em si. Veja [Smart Caminhada](pt-BR-Smart-Walking).

Padrões da câmera: `[` alterna ângulos de construção, `]` + roda ajusta a distância, e **F8** entra/sai da edição de layout. Cada ação pode ser reatribuída. Fora do Modo de Edição, as sobreposições não interceptam cliques de colocação. Câmeras fornecidas com poses absolutas do mundo usam os controles de mira do mod fornecedor, em vez das teclas de ângulo de construção.

## Repetir uma restauração recente

Segure `U` e pressione `Num 9` para percorrer as predefinições de Restauração Smart que você aplicou nesta sessão (mais recentes primeiro), ou `Num 3` para voltar. Cada uma é ativada assim como pressionar **Aplicar** no Painel Smart — então colocar a mesma restauração repetidamente é apenas mirar, clicar, `U` + `Num 9`, mirar, clicar.

## Toque Duplo em Num 0

Tocar duas vezes em `Num 0` sem segurar nenhuma tecla de modo alterna a Conexão Automática e Extensão Smart para a sessão atual. Isso é útil quando o Smart! está tentando ajudar, mas você deseja uma colocação normal.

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
