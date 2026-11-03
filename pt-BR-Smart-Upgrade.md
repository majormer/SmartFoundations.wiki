[English](Smart-Upgrade) · [Deutsch](de-Smart-Upgrade) · [Español](es-Smart-Upgrade) · [Français](fr-Smart-Upgrade) · [Italiano](it-Smart-Upgrade) · [日本語](ja-Smart-Upgrade) · [한국어](ko-Smart-Upgrade) · [Polski](pl-Smart-Upgrade) · [Português (Brasil)](pt-BR-Smart-Upgrade) · [Русский](ru-Smart-Upgrade) · [Türkçe](tr-Smart-Upgrade) · [简体中文](zh-Hans-Smart-Upgrade) · [繁體中文](zh-Hant-Smart-Upgrade) · [Български](bg-Smart-Upgrade) · [Magyar](hu-Smart-Upgrade) · [Norsk](no-Smart-Upgrade) · [Українська](uk-Smart-Upgrade) · [Tiếng Việt](vi-Smart-Upgrade) · [العربية](ar-Smart-Upgrade) · [فارسی](fa-Smart-Upgrade) · [ไทย](th-Smart-Upgrade)

> As capturas de tela compartilhadas mostram a interface em inglês.

# Atualização da Smart

A Atualização da Smart ajuda a substituir infraestruturas antigas após você desbloquear níveis melhores.

Use-a quando quiser atualizar muitas esteiras, esteiras verticais, tubulações ou postes de energia sem substituir cada um manualmente.

## O Que Ela Pode Atualizar

| Tipo | Suportado |
|------|-----------|
| Esteiras de transporte | Sim, v.1-v.6 |
| Esteiras verticais | Sim, v.1-v.6 |
| Tubulações | Sim, v.1-v.2 |
| Postes de energia | Sim, v.1-v.3 |
| Conectores de Parede | Sim, v.1-v.3 |
| Mineradoras | Apenas atualização; retém o nó de recurso padrão |
| Torres de energia | Apenas contexto de varredura/travessia |

## Fluxo Básico

1. Abra **K → Atualizar** com um edifício suportado selecionado. Esteiras, tubulações e fios/cabos elétricos podem abrir esta tarefa diretamente.
2. Escolha um modo de varredura.
3. Varra itens próximos ou uma rede conectada.
4. Escolha a família e o nível alvo — e, em uma varredura de rede, opcionalmente um único nível de origem para atualizar apenas esse nível.
5. Revise os custos de materiais.
6. Execute a atualização.

Postes de energia e conectores de parede ainda abrem o Painel normal da Smart quando selecionados para que possam ser escalonados. Para atualizá-los, abra a Atualização da Smart a partir de um fio/cabo elétrico ou use os modos de varredura.

## Modos de Varredura

A Atualização da Smart pode varrer:

- Um raio ao seu redor.
- O mapa inteiro usando o raio `0`.
- Uma rede conectada começando de um edifício âncora.

A travessia de rede é útil quando você quer atualizar uma linha de esteira, linha de tubulação ou rede de energia sem tocar em itens próximos não relacionados. Para **Rede**, pressione **Selecionar Alvo** e clique no edifício desejado no mundo fora do Painel. O próprio Painel não passa cliques. Um clique no alvo conclui a seleção; Esc cancela. Um clique inválido mantém o alvo anterior. Selecionar um novo alvo limpa a varredura e os custos antigos, então varra novamente antes de atualizar. O nível selecionado não escolhe a rede alvo. A travessia segue tubulações através de cruzamentos e junções em T e é atualizada após uma atualização.

## Direcionamento de Nível para Nível

Uma varredura de rede lista os níveis encontrados na rota conectada e permite escolher quais atualizar:

- Clique em um nível específico — por exemplo, **v.2** — para atualizar **apenas** esse nível para o seu alvo. Atualize suas esteiras v.2 para v.3 e deixe as v.4 intactas.
- Escolha **Todos os níveis** para trazer cada nível diferente de esteira, esteira vertical ou tubulação para o alvo selecionado. Isso pode atualizar alguns níveis e rebaixar outros na mesma rota.

Isso corresponde ao controle de nível que a varredura por raio já tinha.

## Rebaixando a Logística

Escolha um nível alvo inferior já desbloqueado para rebaixar esteiras, esteiras verticais ou tubulações. Uma linha de nível de origem específico altera apenas esse nível; **Todos os níveis** altera cada nível logístico diferente na rede selecionada.

Postes de energia e conectores de parede permanecem apenas para atualização, mesmo em uma seleção de Todos os níveis. Rebaixamentos usam a mesma contabilidade de custos de substituição e reembolsos abaixo.

## Custos e Reembolsos

A Atualização da Smart calcula o custo do novo item e subtrai o reembolso do item antigo. Ela usa seu inventário e armazenamento central de acordo com suas preferências normais.

Se houver excesso de reembolsos, a Smart! pode gerar uma caixa de demolição perto de você.

## Manter grupos de demolição

**Preservar grupos de demolição** está ativado por padrão. Substituições suportadas retêm seu grupo original da Smart, incluindo grupos com apenas um edifício. A propriedade padrão do Designer é retida dentro de um Criador de Projetos. Desativar a opção pula a transferência de membros da Smart; ela não remove a associação já preservada pela substituição padrão.

Mineradoras e famílias de energia/capacidade são apenas para atualização. Rebaixamentos de logística permanecem disponíveis para esteiras, esteiras verticais e tubulações. Uma substituição rejeitada ou recursos insuficientes deixam o original no lugar.

## Aviso sobre Esteiras

Smart! coordena a substituição de esteiras e elevadores com a propriedade nativa das esteiras e a transferência de itens. A carga existente pertence à operação de substituição; ela não deve ser duplicada nem descartada. Uma pré-verificação falha deixa o original intacto. Uma vez que a construção tenha começado, uma operação incompleta ou cancelada não é uma promessa de reversão completa. Se o Smart! relatar operação incompleta, inspecione o resultado e retenha o log do jogo antes de tentar novamente. Salvar e recarregar não é uma reparação garantida.

## Exemplos no jogo

![Um resultado de Raio selecionado mostra o nível alvo e os custos de materiais antes da Atualização.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/upgrade-materials.png)

Um resultado de Raio selecionado mostra o nível alvo e os custos de materiais antes da Atualização.

![A Atualização de Rede tem uma esteira existente selecionada e resultados de varredura preenchidos. A varredura não gasta materiais.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/upgrade-network.png)

A Atualização de Rede tem uma esteira existente selecionada e resultados de varredura preenchidos. A varredura não gasta materiais.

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
