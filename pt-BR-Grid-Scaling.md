[English](Grid-Scaling) · [Deutsch](de-Grid-Scaling) · [Español](es-Grid-Scaling) · [Français](fr-Grid-Scaling) · [Italiano](it-Grid-Scaling) · [日本語](ja-Grid-Scaling) · [한국어](ko-Grid-Scaling) · [Polski](pl-Grid-Scaling) · [Português (Brasil)](pt-BR-Grid-Scaling) · [Русский](ru-Grid-Scaling) · [Türkçe](tr-Grid-Scaling) · [简体中文](zh-Hans-Grid-Scaling) · [繁體中文](zh-Hant-Grid-Scaling) · [Български](bg-Grid-Scaling) · [Magyar](hu-Grid-Scaling) · [Norsk](no-Grid-Scaling) · [Українська](uk-Grid-Scaling) · [Tiếng Việt](vi-Grid-Scaling) · [العربية](ar-Grid-Scaling) · [فارسی](fa-Grid-Scaling) · [ไทย](th-Grid-Scaling)

> As capturas de tela compartilhadas mostram a interface em inglês.

# Escalonamento de Grade

O Escalonamento de Grade é o principal recurso do Smart!. Ele permite que uma prévia da Ferramenta de Construção FICSIT se torne muitos construíveis.

Use-o para:

- Grandes plataformas de Fundações.
- Fileiras de máquinas.
- Paredes de Armazenamento.
- Paredes, Rampas, barreiras e outros construíveis simples repetidos.

![Contagens de grade e suas prévias de Fundações correspondentes](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/scaling.png)

## Como Usar

1. Equipe um construível.
2. Aponte para onde você deseja que o primeiro construível vá.
3. Aumente X, Y ou Z até que a prévia corresponda ao layout desejado.
4. Clique uma vez para construir a grade inteira.

O Smart! mostra a prévia completa antes de você confirmar. Cada construível copiado custa materiais.

## Controles de painel, roda e teclado

- **Painel:** abra **K → Escalonamento**, insira as contagens de **Grade** X/Y/Z e use o botão de direção de cada eixo. Pressione **Aplicar** se as edições de colocação imediata estiverem desativadas.
- **Roda do mouse:** segure `X` para X, `Z` para Y ou `X + Z` para Z, depois role.
- **Teclado numérico:** use `8/5` para X, `6/4` para Y e `9/3` para Z.

O HUD em tempo de execução relata a grade e o ajuste ativo. Controles relativos ao jogador alteram como os controles mundiais escolhem a direção; o Painel mantém X/Y/Z da grade. Veja [Controles](pt-BR-Controls) e [Transformações](pt-BR-Transforms).

## Entendendo X, Y e Z

| Eixo | Em linguagem simples |
|------|-------------------|
| X | Frente/trás a partir do construível inicial |
| Y | Esquerda/direita a partir do construível inicial |
| Z | Camadas para cima/para baixo |

A direção exata segue a rotação do construível. Se você girar o holograma, a grade gira junto.

## Valores Negativos

Use os botões de direção +/− por eixo do Painel, ou os controles direcionais correspondentes, para crescer uma grade na direção oposta. Isso é útil quando o ponto inicial está no lado oposto de um layout e você deseja que a grade cresça em sua direção.

Para o fluxo de trabalho completo de colocação de esteiras verticais, veja [Grades de Esteira Vertical](pt-BR-Conveyor-Lift-Grids).

## Formas selecionadas e eixos especiais

Esteiras verticais v.1–v.6 podem ser repetidas após selecionar a primeira extremidade, altura e direção superior. As cópias mantêm a forma e o fluxo da esteira vertical; cada uma precisa de seu próprio anexo nativo adequado. Pilares nativos usam sua inclinação aceita para cópias e espaçamento. Suportes de parede para Tubulação e Hipertubo seguem a rotação do pai selecionado, incluindo rotas verticais. As setas e os Controles relativos ao jogador usam o mesmo referencial; o Painel mantém os campos X/Y/Z.

Vigas mantêm o comprimento e modo selecionados, Escadas mantêm o espaçamento de segmento nativo e Plataformas de salto mantêm seu ângulo de lançamento selecionado. Grades de placas oferecem suportes **Auto / Nenhum**; use o ajuste comum para posicioná-las. As permissões de montagem e colocação nativas ainda se aplicam.

## Grandes Grades

Smart! foi projetado para escalar em grande escala. Pré-visualizações grandes usam representações mais leves onde suportado, e aumentar uma grade adiciona a nova parte — tudo o que você já colocou permanece no lugar, em vez de redesenhar toda a pré-visualização. Pular direto para uma grade muito grande preenche progressivamente em um ou dois momentos, em vez de congelar enquanto tudo aparece de uma vez. (Grades extremamente grandes ainda são limitadas pela capacidade do motor do jogo de lidar com tudo de uma vez; Smart! avisará você ao se aproximar desse limite. Se uma colocação for grande demais para o jogo aceitar em um único clique, Smart! agora a recusa com uma mensagem "Colocação muito grande" em vez de falhar silenciosamente — sua pré-visualização permanece ativa, então basta reduzir a escala um ou dois passos, colocar e continuar a grade a partir daí.)

## Construíveis Suportados

Smart! funciona melhor com construíveis padrão que têm um tamanho conhecido e comportamento de colocação normal. Alguns hologramas especiais de Satisfactory são mais complicados e podem precisar de suporte dedicado do Smart!.

Construíveis do tipo poste também escalam — Suportes de esteira, Suportes para Tubulação e Suporte de Parede para Tubulação — e Smart! mantém sua altura (e o ângulo superior de um suporte de tubulação) ao longo de toda a linha. Ao escalar uma linha de suportes, Smart! também pode construir a esteira ou tubulação entre eles; veja [Auto-Connect](pt-BR-Auto-Connect).

Conectores de Parede v.1-v.3 de um e dois lados suportam escalonamento de grade com um intervalo padrão de 1 m. Suas pré-visualizações de energia respeitam a capacidade de conexão de cada face do conector.

Se um construível não escalar corretamente, tente um teste menor primeiro e reporte o nome do construível em um problema (issue).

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
