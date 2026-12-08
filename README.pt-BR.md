# Proposta de projeto: geração de imagem autoregressiva 100% local no celular

## Para quem é esta proposta

Para os desenvolvedores e comunidades de IA local no celular — Pocket LLM, Blorple, Local Dream, PocketPal AI — e para as comunidades de GitHub, Telegram, Discord e Hugging Face onde esse assunto vive.

## Quem sou eu

Sou o Daniel, desenvolvedor mobile no Brasil. Desenvolvo só pelo celular (Samsung Galaxy A54). Sou autor da extensão open-source Ibis Search para Firefox, trabalho com bots (Telegram, Discord e Grok) e fui testador do Pocket LLM, onde tenho o Pro. Uso geração de imagem local no celular todos os dias — e é daí que vem esta proposta.

## O problema

1. **Para criar imagens com IA hoje, ou você paga por imagem na nuvem, ou precisa de um PC com placa de vídeo cara.** Nuvem exige internet boa, cartão e conta. PC com GPU está fora do alcance de centenas de milhões de pessoas que só têm um celular Android. Para elas, os dois caminhos são fechados.

2. **Os apps de geração local que existem usam difusão (Stable Diffusion, SDXL e derivados).** O usuário precisa ajustar CFG, steps e sampler na mão, e o resultado muitas vezes sai "derretido". É uma experiência arcaica: o usuário faz o trabalho que o programa deveria fazer.

3. **Há uma demanda enorme e mal atendida por modelos sem censura (uncensored) que rodem no celular.** Nos servidores e comunidades, é um dos pedidos mais repetidos — e a oferta é quase nenhuma.

## O que já existe — e o que falta

Os modelos autoregressivos de imagem (estilo Grok Imagine / Aurora, GPT-4o image, Nano Banana) funcionam de outro jeito: em vez de começar do ruído e ir limpando a imagem passo a passo, eles preveem a imagem token por token, como um modelo de linguagem prevê palavras. Resultado: prompt entra, imagem sai — sem CFG, sem steps, sem tunagem na mão.

Os melhores são fechados e só existem via API. Mas os abertos existem: Janus-Pro-1B (DeepSeek) e BAGEL (ByteDance). E o Janus-Pro-1B já existe em GGUF de ~1,1 GB (Q4_K_M), pronto para celular.

Mas ninguém colocou isso para rodar num app de celular. O bloqueio é técnico e específico: os runtimes mobile (llama.cpp e companhia) foram feitos para texto. O llama.cpp implementou o Janus-Pro só para *entender* imagem (PR #16906, novembro de 2025); falta o decodificador VQ — a peça que transforma os tokens de imagem em pixels. Alguém já implementou isso em PC (projeto PC-AI, runtime candle). Ninguém levou para o celular.

Ou seja: o modelo existe, o formato existe, a prova de conceito existe. Falta o runtime mobile e o app em volta dele.

## O projeto

Construir a peça que falta: um runtime e um aplicativo open-source (MIT) que rode modelos pequenos de imagem autoregressiva 100% no celular — sem nuvem, sem pagar por imagem, sem conta.

- **Começo:** Janus-Pro-1B (384×384, ~1,1 GB em Q4_K_M), com o decodificador VQ implementado para Android.
- **O usuário baixa o modelo do Hugging Face e gera offline, no aparelho.**
- **Distribuição:** APK no GitHub — o caminho que o nicho já usa para conteúdo sem filtro, como o Local Dream faz — com build filtrada na Play Store, se for o caso.
- **Depois:** catálogo de modelos curados, presets e a camada de agente: o app entende o pedido em linguagem comum e resolve os detalhes sozinho. Nada de tunar parâmetro na mão.

## O que este projeto não é

- **Não é embrulhar uma API** (Grok, OpenAI, Gemini): isso recria o modelo de nuvem paga que o projeto existe para quebrar.
- **Não é mais um app de difusão / SDXL** com CFG e steps.
- **Não é promessa de qualidade de Grok Imagine na primeira versão.** A primeira versão será lenta e simples. O objetivo dela é provar que roda.

## Roadmap

- **Fase 0 — Validação:** Janus-Pro-1B gerando uma imagem no meu A54 (teste em andamento).
- **Fase 1 — Protótipo do runtime:** VQ decode no Android, uma imagem gerada no aparelho.
- **Fase 2 — App mínimo:** baixar modelo do Hugging Face, digitar o prompt, gerar offline.
- **Fase 3 — Catálogo, presets e camada de agente.**
- **Fase 4 — Parcerias e distribuição.**

## O que estou buscando

- **Colaboradores:** quem manje de Rust, C++, Kotlin, llama.cpp, ONNX / LiteRT, ou já tenha portado modelo para celular.
- **Testadores** com celulares Android diferentes — principalmente aparelhos de entrada.
- **Conversa com os desenvolvedores de Pocket LLM, Blorple, Local Dream e PocketPal** sobre integração: a peça que falta pode viver dentro de um app que já existe, não precisa ser um app novo.
- **Feedback honesto:** onde estou errado, o que estou subestimando.

## Licenças e distribuição

Código MIT. Modelos mantêm as licenças originais. Conteúdo sem filtro distribuído fora das lojas (GitHub / APK), como o nicho já faz.

---

# Resumo simples — para qualquer pessoa entender a ideia

Hoje, para criar uma imagem com inteligência artificial, você precisa de internet e pagar por cada imagem — ou ter um computador caro com placa de vídeo. Quem só tem um celular, que é a maioria das pessoas no Brasil e em muitos países pobres, fica de fora.

A ideia deste projeto é um aplicativo que cria imagens dentro do próprio celular, sem internet e sem pagar por imagem. Você escreve o que quer, com palavras normais, e a imagem aparece. Sem ajuste complicado, sem configuração estranha.

Isso é possível porque existe um tipo novo de inteligência artificial que "desenha" de um jeito diferente. Os aplicativos de hoje funcionam assim: começam com uma imagem toda borrada e vão limpando aos poucos — e é por isso que as imagens saem tortas e derretidas, e que o usuário precisa ficar ajustando um monte de botões. O tipo novo funciona como quem escreve uma frase: vai montando a imagem pedacinho por pedacinho, um depois do outro, entendendo o que está desenhando. É o mesmo jeito que o Grok Imagine funciona.

Por que ninguém fez isso no celular ainda? Porque falta uma peça no meio do caminho. Os programas que rodam inteligência artificial no celular foram feitos para texto, não para imagem. Essa peça já existe no computador, mas ninguém levou ela para o celular. Este projeto é construir essa peça.

O que muda na vida de quem usar: qualquer pessoa com um celular comum vai poder criar imagens com inteligência artificial de graça, sem internet e sem pagar por imagem — para trabalho, estudo, arte, vendas, o que for.
