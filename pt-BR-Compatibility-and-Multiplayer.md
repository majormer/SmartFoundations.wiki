[English](Compatibility-and-Multiplayer) · [Deutsch](de-Compatibility-and-Multiplayer) · [Español](es-Compatibility-and-Multiplayer) · [Français](fr-Compatibility-and-Multiplayer) · [Italiano](it-Compatibility-and-Multiplayer) · [日本語](ja-Compatibility-and-Multiplayer) · [한국어](ko-Compatibility-and-Multiplayer) · [Polski](pl-Compatibility-and-Multiplayer) · [Português (Brasil)](pt-BR-Compatibility-and-Multiplayer) · [Русский](ru-Compatibility-and-Multiplayer) · [Türkçe](tr-Compatibility-and-Multiplayer) · [简体中文](zh-Hans-Compatibility-and-Multiplayer) · [繁體中文](zh-Hant-Compatibility-and-Multiplayer) · [Български](bg-Compatibility-and-Multiplayer) · [Magyar](hu-Compatibility-and-Multiplayer) · [Norsk](no-Compatibility-and-Multiplayer) · [Українська](uk-Compatibility-and-Multiplayer) · [Tiếng Việt](vi-Compatibility-and-Multiplayer) · [العربية](ar-Compatibility-and-Multiplayer) · [فارسی](fa-Compatibility-and-Multiplayer) · [ไทย](th-Compatibility-and-Multiplayer)

# Compatibilidade e Multijogador

O Smart! foi projetado para ser amigável a salvamentos. Ele coloca edifícios normais de Satisfactory e cobra custos normais de materiais.

## Versão do Jogo Suportada

O Smart! 35.0.0 tem como alvo **Satisfactory 1.2.4 / CL 502094 ou mais recente** e **SML 3.12.x**. Atualize o jogo e o carregador de mods antes de instalar. Versões antigas do jogo não são suportadas.

O Smart Camera 2.0 e o Smart! 35.0 devem ser atualizados como um par compatível quando ambos estiverem instalados. A Câmera também funciona sozinha; as ferramentas de construção do Smart não exigem a Câmera. As preferências da Câmera e a aparência do HUD pertencem a cada jogador local, não a todos no servidor.

## Segurança do Salvamento

Se você remover o Smart!, os edifícios que ele colocou devem permanecer como edifícios normais de Satisfactory. Você perde as ferramentas de conveniência do Smart!, mas a fábrica ainda deve ser carregável.

## Outros Mods

O Smart! funciona melhor com:

- Construíveis nativos.
- Construíveis de mods que se comportam como construíveis normais de Satisfactory.
- Posicionamento padrão e comportamento de holograma.

Alguns construíveis de mods ou incomuns podem não escalar corretamente até que o Smart! tenha suporte explícito para eles.

## Multijogador

O Smart! funciona em multiplayer em servidores dedicados. Todos os recursos do Smart! — Escalonamento de Grade, Conexão Automática (esteiras, tubulações e energia), Projetos do Smart, Extensão, Atualização do Smart, Restauração do Smart e Demolição do Smart — funcionam quando você joga como cliente, com custos de construção normais. Tudo o que o Smart! coloca é uma construção padrão do jogo, totalmente replicada: outros jogadores podem vê-la, usá-la e demoli-la, exatamente como se você a tivesse construído manualmente.

- **Servidores dedicados:** tanto Windows quanto Linux são suportados.
- **Limite de tamanho dos Projetos do Smart:** uma única colocação de grade de projeto em um servidor tem um limite (aproximadamente alguns milhares de edifícios, ou algumas centenas de esteiras/tubulações de conexão, o que vier primeiro). Se ultrapassar esse limite, o Smart! recusa a colocação — o HUD informa para construir em seções menores, e a grade permanece ativa para que você possa fazê-lo. O limite seguro de carga de construção também se aplica em sessões de jogador único e de servidor de escuta. Desative a [Assistência do Smart](pt-BR-Smart-Assistance) e selecione a receita novamente para colocar um grande projeto padrão normalmente.
- **Grandes grades são construídas progressivamente:** confirmar uma construção escalada muito grande a constrói em segundo plano ao longo de alguns momentos, para que o servidor permaneça responsivo e ninguém seja desconectado enquanto ela é construída.
- **Para administradores de servidor:** instale a mesma versão do Smart! no servidor e em todos os clientes. O Gerenciador de Mods mantém essas versões correspondentes quando você atualiza.
- **Smart Camera** (o mod complementar) também funciona em multiplayer.

O multiplayer é mais recente que o jogador único, então, se algo se comportar de forma diferente em uma sessão multiplayer do que em jogador único, isso é um bug — por favor, reporte-o no GitHub ou Discord, e mencione o que você estava construindo e se você era o anfitrião ou um cliente.

A alternância de assistência da sessão de cada jogador afeta apenas suas próprias ferramentas de construção. A Extensão/Restauração remota mantém a prévia e as configurações do anfitrião do servidor de escuta separadas da operação do cliente.

## Relatórios Conhecidos Ainda Sob Investigação

- Travamentos intermitentes de chuva/demolição ([#514](https://github.com/majormer/SmartFoundations/issues/514)); a proteção foi melhorada, mas a causa subjacente não foi resolvida.
Os perfis de espaçamento de edifícios de terceiros geralmente não são mantidos. O espaçamento manual compatível é uma solução alternativa, não uma promessa de suporte para o conjunto completo de edifícios de outro mod.

Ao reportar esses problemas, inclua as versões do jogo/Smart!/SML, se você é anfitrião ou cliente, o layout e as configurações, outros mods instalados e um save ou projeto que reproduza o comportamento, quando disponível.

## Criador de Projetos

As colocações nativas suportadas mantêm a propriedade do Criador de Projetos, para que sejam capturadas quando o Projeto é salvo. O Smart não remove as restrições nativas do Criador de Projetos: um edifício inválido lá no jogo base não se torna válido através do Smart. Consulte [Edifícios Suportados](pt-BR-Supported-Buildings) para os fluxos de trabalho aplicáveis.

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
