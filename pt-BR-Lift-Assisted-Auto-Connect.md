[English](Lift-Assisted-Auto-Connect) · [Deutsch](de-Lift-Assisted-Auto-Connect) · [Español](es-Lift-Assisted-Auto-Connect) · [Français](fr-Lift-Assisted-Auto-Connect) · [Italiano](it-Lift-Assisted-Auto-Connect) · [日本語](ja-Lift-Assisted-Auto-Connect) · [한국어](ko-Lift-Assisted-Auto-Connect) · [Polski](pl-Lift-Assisted-Auto-Connect) · [Português (Brasil)](pt-BR-Lift-Assisted-Auto-Connect) · [Русский](ru-Lift-Assisted-Auto-Connect) · [Türkçe](tr-Lift-Assisted-Auto-Connect) · [简体中文](zh-Hans-Lift-Assisted-Auto-Connect) · [繁體中文](zh-Hant-Lift-Assisted-Auto-Connect) · [Български](bg-Lift-Assisted-Auto-Connect) · [Magyar](hu-Lift-Assisted-Auto-Connect) · [Norsk](no-Lift-Assisted-Auto-Connect) · [Українська](uk-Lift-Assisted-Auto-Connect) · [Tiếng Việt](vi-Lift-Assisted-Auto-Connect) · [العربية](ar-Lift-Assisted-Auto-Connect) · [فارسی](fa-Lift-Assisted-Auto-Connect) · [ไทย](th-Lift-Assisted-Auto-Connect)

> As capturas de tela compartilhadas mostram a interface em inglês.

# Auto-Conexão assistida por esteira vertical

Use esteiras verticais quando um divisor ou unificador estiver acima ou abaixo da conexão da máquina. O Smart pode lidar com a diferença de altura com uma esteira vertical e manter o nível da esteira de conexão da máquina.

| Opção de Conexão de Fábrica | Resultado |
|---|---|
| **Somente Esteiras** | Roteamento de esteira comum; o padrão |
| **Esteira vertical no Distribuidor** | Esteira vertical ao lado do divisor/unificador, com uma esteira plana até a máquina |
| **Esteira vertical no Edifício** | Esteira vertical ao lado do edifício, com uma esteira plana a partir do distribuidor |

## Exemplo: uma linha de entrada de Fabricante

1. Posicione a linha de Fabricantes e selecione um divisor compatível.
2. Abra **K → Escalonamento** e ative a Auto-Conexão de Esteiras.
3. Em **Conexão de Fábrica**, escolha a localização da esteira vertical.
4. Use contagens de grade, espaçamento, deslocamento e escalonamento Z para organizar os distribuidores nas alturas e distâncias de entrada desejadas.
5. Inspecione cada esteira vertical, esteira plana, seta de fluxo e o custo completo de materiais antes de construir.

As mesmas escolhas se aplicam a layouts de unificador/saída compatíveis. As regras existentes de seleção de porta ainda decidem quais portas são elegíveis; escolher uma localização de esteira vertical não solicita conexões a todas as portas de máquinas próximas.

Acoplamentos diretos padrão correspondentes omitem uma esteira desnecessária e seu custo. Caso contrário, você paga pelas novas esteiras e esteiras verticais. Desbloqueios, regras de acoplamento, limites de forma padrão e recursos disponíveis ainda se aplicam. Uma rota que não pode ser construída com segurança não é permissão para ignorar essas regras.

Os padrões globais estão sob Auto-Conexão de Esteiras; as opções de conexão da construção atual estão ativas no Painel. Veja [Auto-Conexão](pt-BR-Auto-Connect), [Referência de Configurações](pt-BR-Settings-Reference) e [Grades de Esteira Vertical](pt-BR-Conveyor-Lift-Grids).

## Controles e feedback

A escolha da localização da esteira vertical é uma opção do Painel ou das configurações do mod, não um modo de roda. Use **K → Escalonamento → Conexão de Fábrica** para a prévia atual, ou Auto-Conexão de Esteiras nas configurações do mod para o padrão. Organize a grade de distribuidores através do Painel ou dos controles de [escalonamento](pt-BR-Grid-Scaling) e [transformação](pt-BR-Transforms) da roda/teclado numérico. `U` abre as configurações de conexão em distribuidores compatíveis.

O HUD reporta valores de grade e transformação; a prévia no mundo deve mostrar as esteiras, esteiras verticais e setas de fluxo propostas. O custo completo é mostrado antes da construção. Não infira uma rota de esteira vertical válida apenas a partir de prévias de divisores flutuantes.

## Compare as posições das esteiras verticais

Estas vistas laterais equivalentes mostram os mesmos dois Construtores e a grade elevada de divisores. As peças ciano são as conexões propostas; as máquinas já estão construídas.

![Esteira vertical no edifício: esteiras verticais junto às entradas dos Construtores, com esteiras horizontais vindas dos divisores elevados.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/lift-at-building-side.png)

**Esteira vertical no edifício:** as esteiras verticais ficam junto às entradas dos Construtores. As esteiras horizontais vão dos divisores elevados até o topo das esteiras verticais.

![Esteira vertical no distribuidor: esteiras verticais abaixo dos divisores, com esteiras horizontais mais baixas em direção às entradas dos Construtores.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/lift-at-distributor-side.png)

**Esteira vertical no distribuidor:** as esteiras verticais ficam abaixo dos divisores. As conexões horizontais com as máquinas ficam na altura inferior das entradas. São prévias ainda não construídas; confira o custo total de materiais antes de construir.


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
