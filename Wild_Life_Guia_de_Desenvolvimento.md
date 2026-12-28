# Wild Life — guia de desenvolvimento

**Primeiro objetivo:** em uma partida de cerca de dez minutos, um jogador novo consegue caçar, subir um atributo, equipar duas partes animais e usar a combinação para derrotar um chefe. Dez minutos é uma meta de design para testar. O mapa vasto, o PvP e os eventos continuam como objetivos do jogo completo.

## Ferramentas e skills

O plugin oficial Roblox Studio já está habilitado no Codex. Para usá-lo, abra o projeto de Wild Life no Studio e habilite a conexão MCP em Assistant. Quando o projeto aparecer como conectado, consulte as skills oferecidas pela sua versão. [Plugin oficial no GitHub](https://github.com/Roblox/roblox-studio-agent-plugin) · [Conexão no Creator Hub](https://create.roblox.com/docs/studio/mcp)

| Quando | O que usar | Aplicação em Wild Life |
|---|---|---|
| Definir as peças | `imagegen`, já disponível no Codex | Uma prancha com frente, lado e escala de referência para o modelador. Aprove a silhueta antes de produzir variações. |
| Modelar | Blockbench, editor 3D gratuito com versão web | Modele a primeira pata, pinte a textura, exporte em glTF e verifique escala, pivô e textura no importador do Studio. [Editor](https://www.blockbench.net/) · [Importador](https://create.roblox.com/docs/studio/importer) |
| Testar inventário e equipamento | `rbx-unit-test` e `rbx-debug` no Studio | Verifique se a troca de patas remove o bônus anterior e se a recompensa de uma missão é entregue uma única vez. |
| Validar no celular | `rbx-device-simulator-lua` e `rbx-perf-profiling` no Studio | Confira os comandos de ataque e esquiva no emulador. Meça desempenho durante o golpe e confirme a resposta ao toque em aparelho físico. [Modos de teste](https://create.roblox.com/docs/studio/testing-modes) |
| Preparar o PvP | `rbx-network-simulator` no Studio | Rode uma luta com dois jogadores e latência simulada. Compare quem acertou, quanto dano entrou e o que cada jogador viu. |
| Entender a primeira sessão | `rbx-instrument-analytics` no Studio | Meça entrada, primeira caça, primeira peça equipada, primeiro combo e primeiro chefe derrotado. [Funis no Creator Hub](https://create.roblox.com/docs/production/analytics/funnel-events) |
| Rever um vídeo | `video-tool:video-understanding`, já disponível no Codex | Envie um trecho curto de playtest e peça o instante em que o jogador perde de vista o alvo ou procura um botão. |

## Como economizar na arte e no código

Use 3D de poucos polígonos com texturas pixeladas. Comece com um corpo-base animado e pontos de encaixe para patas, pernas e tronco. Faça uma pata de urso larga o bastante para ser reconhecida pela silhueta no celular. Teste se ela atravessa o torso durante a corrida e se esconde o adversário durante o ataque. Só então produza as outras peças. Prefira pintar detalhes numa textura a criar um objeto para cada quadradinho.

Separe o item de sua origem. A mesma pata tem um identificador, um encaixe, uma aparência e uma habilidade. Missão, chefe, loja e roleta chamam a mesma rotina de recompensa. O servidor registra posse, atributos, dano e recompensas. O cliente apresenta controles, animações e efeitos. Isso permite mudar a chance de obter a pata sem reescrever o golpe.

Use uma pasta exclusiva de Wild Life. No seu projeto GlitchCrew, `src/Equipment.luau` já mostra como prender um modelo à mão e remover o anterior. É um exemplo para o primeiro teste. Para a produção, acrescente encaixes independentes e valide troca, renascimento e reconexão. No projeto Bear Valley, o guia de skills registra divergências entre os arquivos locais e o place. Para Wild Life, defina desde o início onde cada script será editado. Rojo é uma opção se você quiser manter os scripts em arquivos de texto sob Git e sincronizá-los com o Studio. [Rojo no Creator Hub](https://create.roblox.com/docs/projects/rojo)

## Ordem de produção

| Marco | Entrega jogável | Critério para ampliar |
|---|---|---|
| 1. O combo | Clareira pequena, corpo-base, patas de urso, pernas de tigre, ataque e esquiva. As duas peças ficam disponíveis para teste. | Um jogador novo equipa as peças e acerta o salto seguido da pancada, inclusive no celular. Outro jogador enxerga a mesma transformação. |
| 2. A primeira caçada | Uma missão de combate dá as pernas. Um urso jovem dá XP. Um chefe com ataque sinalizado dá as patas. Inventário e atributos são salvos. | O jogador conclui a caçada sozinho, entende qual peça ganhou e reencontra seu equipamento ao sair e voltar. |
| 3. A primeira disputa | Duelo opcional entre dois jogadores usando o mesmo combate do mundo. | As duas telas concordam sobre o resultado. O adversário vê o aviso do ataque e tem oportunidade de esquivar. |
| 4. O mundo cresce | Segunda região, chefe do tigre e novas combinações. Introduza a loja, depois a roleta com giros obtidos jogando, e um evento com recompensa própria. | O segundo bioma usa o mesmo sistema de itens. Jogadores conseguem explicar qual peça querem buscar em seguida e por quê. |

Comece com três a cinco pessoas que nunca jogaram. Dê apenas o objetivo de derrotar o chefe e observe. Se alguém ganha as patas e sai do inventário sem equipá-las, corrija essa passagem antes de produzir mais chefes. Registre também quem volta no dia seguinte por vontade própria e o que veio tentar. Um grupo pequeno ajuda a encontrar dificuldades; estimar retenção exige mais jogadores.

## Como pedir trabalho ao Codex

Use uma tarefa verificável por vez. Indique o arquivo ou sistema, a mudança e a prova que você quer ver. Guarde no projeto uma página curta com o que já funciona e o próximo teste para continuar em outro chat.

> No projeto Wild Life, faça uma clareira de teste com um corpo-base e dois equipamentos provisórios, patas de urso e pernas de tigre. Quero equipar os dois ao mesmo tempo, saltar e acertar um alvo com a pancada. Teste com dois jogadores no Studio e informe o que cada um viu. Use formas simples enquanto validamos o golpe.

## Referências práticas

- **YouTube:** tutorial do Blockbench sobre forma, mapeamento e pintura de textura. Para o primeiro exercício, reproduza o processo com uma pata original de Wild Life. [Modelagem low-poly com textura pixelada](https://www.youtube.com/watch?v=WbyCbA1c8BM)
- **TikTok:** seleção pública de processos curtos de modelagem no Blockbench, consultada por índice externo. Observe em que etapa a silhueta do animal já fica reconhecível. [Seleção via TTAnon](https://ttanon.com/discover/blockbench-low-poly-tutorial)
- **Instagram:** o guia local de Bear Valley já registra o Reel do Oksitaine sobre identificar a primeira dificuldade do jogador. Para Wild Life, observe a passagem entre ganhar a peça e usá-la. O conteúdo dessa referência foi consultado pelo resumo local. [Reel](https://www.instagram.com/oksitaine/reel/DheI_CoyJqK/)
