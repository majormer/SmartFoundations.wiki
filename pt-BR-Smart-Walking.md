[English](Smart-Walking) · [Deutsch](de-Smart-Walking) · [Español](es-Smart-Walking) · [Français](fr-Smart-Walking) · [Italiano](it-Smart-Walking) · [日本語](ja-Smart-Walking) · [한국어](ko-Smart-Walking) · [Polski](pl-Smart-Walking) · [Português (Brasil)](pt-BR-Smart-Walking) · [Русский](ru-Smart-Walking) · [Türkçe](tr-Smart-Walking) · [简体中文](zh-Hans-Smart-Walking) · [繁體中文](zh-Hant-Smart-Walking) · [Български](bg-Smart-Walking) · [Magyar](hu-Smart-Walking) · [Norsk](no-Smart-Walking) · [Українська](uk-Smart-Walking) · [Tiếng Việt](vi-Smart-Walking) · [العربية](ar-Smart-Walking) · [فارسی](fa-Smart-Walking) · [ไทย](th-Smart-Walking)

> As capturas de tela compartilhadas mostram a interface em inglês.

# Caminhada Smart

A Caminhada cria uma rota conectada um segmento por vez. Use para barramento de esteiras, tubulações, Hipertubos, trilhos de trem e Caminhos de Veículo. Ele pré-visualiza a rota antes de construir e cobra os materiais normais para novas construções.

![Caminhada de tubulação de três faixas com uma curva e subida em uma plataforma clara](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/walking-bus.png)

## Iniciar uma nova rota

1. Equipe um **Suporte empilhável de Esteira**, **Suporte empilhável de Tubulação** ou **Suporte empilhável de Hipertubo** para essa família. Para trilhos ou Caminhos de Veículo, selecione o construível nativo correspondente.
2. Aponte para um local de início válido e abra **K → Caminhada**. Construíveis apenas de rota abrem esta tarefa diretamente.
3. Adicione e direcione segmentos. Revise toda a pré-visualização e dispare a Ferramenta de Construção FICSIT para construir.

## Retomar um barramento existente

Segurar uma tubulação ou esteira sozinho não é o ponto de entrada. **Equipe o suporte empilhável correspondente**, mesmo quando quiser continuar a partir de uma tubulação ou esteira existente.

1. Feche o Painel e equipe esse suporte.
2. Aponte para uma **extremidade aberta** da linha existente, ou seu suporte empilhável compatível na extremidade.
3. Abra **K → Caminhada** sem colocar um novo suporte inicial.
4. Verifique o resumo de **Retomar**: faixas, níveis e espaçamento devem descrever o barramento que você pretendia continuar.
5. Avance a nova rota e inspecione as conexões antes de construir.

O Smart pode reconhecer uma seção transversal regular, como quatro linhas lado a lado, um barramento 3×3 ou uma grade manualmente colocada compatível. O início deve ser horizontal e as extremidades devem estar abertas e não ambíguas. Anexos de parede/piso são excluídos. Uma extremidade ocupada ou disposição irregular não é um alvo de retomada válido. A continuação pode subir após o início horizontal.

Linhas e suportes existentes permanecem no lugar; apenas a nova construção é cobrada.

## Adicionar faixas e trabalhar para trás

Aumente a contagem de faixas ou níveis do barramento retomado para adicionar mais linhas. Por exemplo, retome quatro faixas e cresça para seis: as quatro originais permanecem intactas, enquanto o Smart fornece os suportes iniciais ausentes e novas peças de rota para as faixas adicionadas. A expansão não se limita a duas faixas adicionais.

Após construir, retome a partir do início aberto de uma faixa adicionada e caminhe para trás em direção à sua fonte. O fluxo da esteira é preservado por faixa, incluindo barramento cujas esteiras funcionam em direções opostas. Inspecione as setas de fluxo; inverter a direção em que você caminha não deve inverter a direção de transporte de uma esteira existente.

## Direcionar e editar

| Controle | Operação de Caminhada |
|---|---|
| Avançar / Escala X | Adicionar um segmento; diminuir para remover o último segmento |
| Escala Y / Z | Ajustar faixas/níveis do barramento onde suportado |
| Espaçamento | Distância de avanço do segmento |
| Rotação | Curva |
| Degraus | Subir ou descer |
| Deslocamento | Deslocar lateralmente |

Veja [Controles](pt-BR-Controls) para os padrões. Caminhar é **relativo ao segmento**; a escala Relativa ao Jogador não altera esses significados de rota. A Smart Camera pode seguir o segmento líder enquanto você permanece no início.

A aba Caminhada lista o **Avanço, Curva, Subida, Deslocamento** e a direção de **Saída da prévia** de cada segmento. Edite um segmento anterior para remodelar o resto da pré-visualização. Com **Aplicar edições de segmento imediatamente** desligado, os valores visíveis permanecem pendentes até Aplicar. Opções de conexão como nível, roteamento e preferências de fluxo/estilo suportadas são ao vivo e rotuladas separadamente.

![Tabela de segmentos de caminhada, direção de saída da prévia e opções de conexão ao vivo](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/walking-segments.png)

## Regras de família

- As esteiras mantêm as restrições nativas de fluxo, extensão e inclinação. Use esteiras verticais separadamente onde uma esteira não consegue fazer uma subida.
- Tubulações e Hipertubos seguem suas próprias restrições de roteamento nativas. Eles não têm direção de fluxo de itens estilo esteira.
- As curvas de trilho usam roteamento estilo nativo e o **máximo de 100 m se aplica ao trecho curvo de trilho completo**, não apenas à distância reta entre as extremidades. Encurte uma curva ou divida-a em mais segmentos quando necessário. Linhas separadas mantêm para-choques de trem separados.
- Caminhos de Veículo são rotas direcionadas. Conecte-se à extremidade livre apropriada e use a direção de viagem correta. Para testar uma rota concluída com um veículo, forneça as conexões de estação nativas, combustível, energia e cronograma de que ele precisa; um caminho visível sozinho não é um serviço de transporte em execução.

## Construir ou cancelar

Dispare para confirmar a nova rota. Materiais ausentes, extremidades obsoletas ou um segmento inválido nativo impedem a construção; corrija a pré-visualização antes de tentar novamente. Cancele ou guarde a ferramenta para descartar uma rota não construída. Mudar de tarefa avisa quando isso faria perder essa rota.

As prévias de caminhada são locais e a construção é verificada pelo jogo autoritativo no multijogador. Os objetos de rota existentes permanecem como edifícios normais de Satisfactory. Veja [Compatibilidade e Multijogador](pt-BR-Compatibility-and-Multiplayer).

## Exemplos de prévia de transporte

![Uma curva de Caminhada de Trilho e sua aproximação em uma plataforma livre.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/rail-walking.png)

Uma curva de Caminhada de Trilho e sua aproximação em uma plataforma livre.

![Uma vista lateral elevada separa o segmento reto do Caminho de Veículo de sua continuação curva.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/vehicle-walking.png)

Uma vista lateral elevada separa o segmento reto do Caminho de Veículo de sua continuação curva.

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
