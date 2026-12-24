# LILO Assistente Pessoal

Assistente pessoal para Windows que roda no seu computador. Você fala ou escreve, no PC ou no celular, e quem responde é um modelo de
inteligência artificial instalado na sua máquina.

![Painel do LILO Assistente Pessoal, com o estado de cada parte do programa](tela.webp)

> **O instalador ainda não está disponível.** Ele será publicado na aba **Releases**, junto com o guia de instalação.

Este repositório é a página do programa: traz esta apresentação, a licença e, quando sair, o instalador. O código-fonte não é publicado.

## O que ele faz

- **Conversa** por voz ou texto e responde falando, em português.
- **Resume o dia:** agenda, e-mails importantes e avisos.
- **Encontra informações nos seus documentos** por um índice que fica só no seu computador.
- **Passa tarefas** ao Claude Code, ao Antigravity ou ao ChatGPT. Nada é enviado antes de você tocar em **Aprovar**.
- **Painel** com ícone na área de trabalho, que mostra o que está funcionando e guarda os dados das integrações.

## O que é preciso

| Item | Para quê |
|---|---|
| Windows 10 ou 11 de 64 bits | rodar o programa |
| [Ollama](https://ollama.com), gratuito | o modelo que responde no seu computador |
| Placa de vídeo NVIDIA de 12 GB (recomendada) | respostas rápidas; sem ela, o processador responde mais devagar |
| Tailscale (opcional) | usar no celular por uma rede só sua |
| Claude Code, Antigravity ou chave da API da OpenAI (opcionais) | passar tarefas |
| Home Assistant e Amazon Echo (opcionais) | avisos falados pela Alexa |

## O que sai do seu computador

As conversas e os seus documentos ficam na sua máquina. Só saem dela:

- **Pesquisa na internet:** o texto da pesquisa, quando a pergunta pede informação pública.
- **Tarefas que você aprovou:** o pedido e, no Claude Code, trechos dos arquivos que ele ler, para a empresa do serviço.
- **E-mail e agenda, se você ligar:** o programa consulta a sua conta, sem alterar nada nela.
- **Alexa, se você ligar:** o texto falado passa pela Amazon.

O modo isolado desliga a pesquisa, as tarefas e a Alexa de uma vez.

## Licença

Gratuito para uso não comercial (pesquisa, ensino, uso pessoal, instituições públicas e sem fins lucrativos), sob a licença PolyForm
Strict 1.0.0. Não é permitido redistribuir, modificar nem usar comercialmente. Texto completo: [LICENSE](LICENSE).

Produto independente, sem vínculo com as empresas citadas. As marcas pertencem a seus donos e indicam apenas compatibilidade.

Autor: Luiz Dione Barbosa De-Melo
