[English](Auto-Connect) · [Deutsch](de-Auto-Connect) · [Español](es-Auto-Connect) · [Français](fr-Auto-Connect) · [Italiano](it-Auto-Connect) · [日本語](ja-Auto-Connect) · [한국어](ko-Auto-Connect) · [Polski](pl-Auto-Connect) · [Português (Brasil)](pt-BR-Auto-Connect) · [Русский](ru-Auto-Connect) · [Türkçe](tr-Auto-Connect) · [简体中文](zh-Hans-Auto-Connect) · [繁體中文](zh-Hant-Auto-Connect) · [Български](bg-Auto-Connect) · [Magyar](hu-Auto-Connect) · [Norsk](no-Auto-Connect) · [Українська](uk-Auto-Connect) · [Tiếng Việt](vi-Auto-Connect) · [العربية](ar-Auto-Connect) · [فارسی](fa-Auto-Connect) · [ไทย](th-Auto-Connect)

> As capturas de tela compartilhadas mostram a interface em inglês.

# Conexão Automática

A Conexão Automática tenta criar esteiras, tubulações, hipertubos e cabos elétricos para uma prévia do Smart! quando a conexão é óbvia.

Ela é intencionalmente cautelosa. Se o Smart! não tiver certeza de que a conexão é válida, ele a ignora em vez de construir um layout bagunçado ou quebrado.

## Onde alterar conexões

Abra **K → Escalonamento** e use a seção **Conexão Automática** aplicável para a construção selecionada. Em construções de logística suportadas, `U` abre as configurações de conexão. Os padrões globais estão em **Opções → Configurações do Mod → Smart!**; as escolhas da prévia atual estão no Painel. As preferências de conexão são atualizadas ao vivo, independentemente de **Aplicar imediatamente**.

Use o Painel, a roda do mouse ou o teclado numérico para moldar a grade; inspecione as conexões geradas e as setas de direção no mundo antes de construir. O HUD reporta valores de posicionamento em vez de fornecer outro formulário de configurações de conexão. Veja [Controles](pt-BR-Controls) para teclas padrão e comportamento Relativo ao Jogador.

## Conexão Automática de Esteiras

Use a Conexão Automática de Esteiras ao escalonar:

- Divisores.
- Unificadores.
- Suportes de Esteira.
- Fileiras de máquinas com entradas ou saídas próximas.

O Smart! pode prever esteiras entre distribuidores compatíveis e de distribuidores para máquinas próximas.

Veja o guia passo a passo de [Conexão Automática com Esteira Vertical](pt-BR-Lift-Assisted-Auto-Connect).

### Ramificações de distribuidor

Uma ramificação de divisor ou unificador deve estar voltada para a conexão da máquina que ela atende. Smart! permite uma ramificação por fábrica e não envia duas ramificações para o mesmo lado de uma linha de máquinas. Linhas de máquinas opostas podem usar ramificações opostas. Essas regras também se aplicam às variantes Smart, Programável e Prioridade. Gire ou reposicione o distribuidor se a porta desejada estiver voltada para fora; uma porta não utilizada voltada para fora é normal e, por si só, não gera um aviso.

### Conexões de máquinas com esteira vertical

Escolha **Somente Esteiras** (padrão), **Esteira vertical no Distribuidor** ou **Esteira vertical no Edifício** no Painel ou nas configurações globais de Conexão Automática de Esteiras. As opções de esteira vertical lidam com a diferença de altura mantendo o nível da esteira plana na conexão da máquina. Use deslocamento e escalonamento em Z para posicionar divisores ou unificadores em alturas e distâncias diferentes ao longo de uma linha de Fabricante.

O Smart reutiliza as regras existentes de seleção de porta, preserva o fluxo e cobra pelas novas esteiras verticais e esteiras. Acoplamentos diretos nativos correspondentes não precisam de esteira extra e não cobram por uma. Uma esteira vertical não ignora desbloqueios, regras de anexação nativas ou uma rota inválida.

![Esteira vertical no edifício: as prévias ciano de esteiras verticais e horizontais ligam os divisores elevados às entradas dos Construtores existentes.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/lift-at-building-side.png)

Esteira vertical no edifício: as prévias ciano de esteiras verticais e horizontais ligam os divisores elevados às entradas dos Construtores existentes.

## Conexão Automática de Tubulações

Use a Conexão Automática de Tubulações ao escalonar:

- Tubulações cruzadas.
- Suportes de Tubulação (chão e parede).
- Máquinas de fluido.
- Tanques de fluido.

O Smart! pode prever conexões de tubulação onde as extremidades da tubulação são compatíveis.

**Suportes de tubulação escalonados constroem uma linha de tubulação.** Quando você escala uma linha de Suportes para Tubulação ou Suportes de Parede para Tubulação, o Smart! encana uma linha de tubulação conectada entre as cópias — da mesma forma que uma linha escalonada de Suportes de esteira constrói uma linha de esteira. O fluido flui por toda a linha, e o ponto de encaixe de cada suporte permanece livre, então você ainda pode conectar uma tubulação a ele manualmente. A altura do suporte de chão e o ângulo da peça superior se estendem por toda a linha, então uma linha inclinada permanece consistente.

Tubulações geradas herdam a pintura de uma tubulação de origem conectada. Um conector herda a pintura apenas quando suas tubulações conectadas concordam; mover uma prévia para uma conexão sem fonte de pintura restaura sua pintura original.

As configurações de conexão são ao vivo: alterar o nível da tubulação, estilo ou roteamento atualiza a prévia imediatamente. **Aplicar imediatamente** controla a geometria da grade, não essas preferências.

![Uma grade girada de Suportes de Parede para Tubulação com a prévia da tubulação de conexão.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/pipe-wall-rotation.png)

Uma grade girada de Suportes de Parede para Tubulação com a prévia da tubulação de conexão.

### Ramificações de junção de tubulação

As ramificações de junção de tubulação seguem as mesmas regras de orientação e lado da máquina. As portas de Junção em T e de Tubulação cruzada mantêm suas direções reais quando giradas. Smart! ignora uma ramificação inadequada, mantendo as conexões válidas. As verificações de comprimento da rota e inclinação da esteira usam os limites de construção nativos aplicáveis, em vez de um limite universal de 25 m para tubulação ou 30 graus para esteira.

## Conexão Automática de Hipertubos

Use a Conexão Automática de Hipertubos ao escalonar:

- Suportes empilháveis de Hipertubo.
- Suportes de Parede para Hipertubo.

**Suportes de hipertubo escalonados constroem uma linha de hipertubo.** Quando você escala uma linha de Suportes empilháveis de Hipertubo, o Smart! instala uma linha de hipertubo conectada entre as cópias — da mesma forma que uma linha escalonada de Suportes de esteira constrói uma linha de esteira ou Suportes para Tubulação constroem uma linha de tubulação. A linha segue o espaçamento e a altura da linha e pode subir íngreme, e o ponto de encaixe de cada suporte permanece livre, então você ainda pode conectar um hipertubo a ele manualmente.

A Conexão Automática de Hipertubos tem seu **próprio interruptor de ativação e modo de roteamento**, independentes das tubulações — defina-os pelo Painel do Smart, pelas configurações de Conexão Automática durante a construção (segure `U`), ou pela configuração do mod. Veja [Referência de Configurações](pt-BR-Settings-Reference).

## Linhas de suporte de parede rotacionadas

Os filhos de suportes de parede de Tubulação e Hipertubo seguem a rotação completa do pai. O **Rotacionar parede** do Painel oferece **passos de 45°** nativos, incluindo uma linha vertical. Isso é separado da Rotação da grade, que curva uma sequência de cópias.

Nos controles Relativos ao Edifício, Y segue a rota de parede rotacionada. Nos controles Relativos ao Jogador, a entrada vertical segue a direção mais vertical suportada: para uma rota de parede vertical, **X+Z + roda do mouse** aumenta a rota verticalmente enquanto **Z + roda do mouse** aumenta lateralmente. O Painel mantém suas colunas X/Y/Z; use as setas para ver esses eixos. Os conectores de parede de esteira mantêm suas restrições de orientação padrão e usam esteiras verticais para transporte vertical.

![As cópias do Suporte de Parede para Hipertubo mantêm o ângulo selecionado, com uma prévia do trajeto de conexão.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/hypertube-wall-rotation.png)

As cópias do Suporte de Parede para Hipertubo mantêm o ângulo selecionado, com uma prévia do trajeto de conexão.

## Auto-Conexão de Energia

Use a Auto-Conexão de Energia ao escalar:

- Postes de energia.
- Conectores de parede de um e dois lados, v.1-v.3.
- Fileiras de máquinas alimentadas.

Smart! pode conectar postes a postes próximos e, dependendo das configurações e capacidade, conectar máquinas a postes. O modo automático une uma cadeia contínua através de grades de conectores horizontais e verticais. Conectores de dois lados contam os slots disponíveis de cada face separadamente e podem fornecer energia a edifícios não conectados próximos de qualquer face. O alcance nativo do cabo e as capacidades dos soquetes dependentes de desbloqueio ainda se aplicam.

## Se uma Conexão Estiver Faltando

Verifique:

- A Auto-Conexão está ativada no Painel Smart.
- A esteira, tubulação ou nível de energia está disponível.
- A distância é razoável.
- Os conectores estão voltados para direções compatíveis.
- Os postes de energia ainda têm slots de conexão livres.

Alguns layouts ainda precisam de uma conexão manual depois. Isso é normal.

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
