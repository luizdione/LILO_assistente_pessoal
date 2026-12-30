# LILO Assistente Pessoal

Assistente pessoal para Windows que roda no seu computador. Você fala ou escreve, no PC ou no celular, e quem responde é um modelo de
inteligência artificial instalado na sua máquina — **sem precisar instalar Python, Miniforge nem Docker**.

![Painel do LILO Assistente Pessoal, com o estado de cada parte do programa](tela.webp)

Este repositório é a página oficial de distribuição do programa: traz esta apresentação, a licença e, na aba **Releases**, o pacote
compilado para Windows 64 bits (`LILO_Assistente_Pessoal_<versao>_win64.zip` com verificação `.sha256`). O código-fonte permanece fechado.

## O que ele faz

- **Conversa** por voz ou texto e responde falando em português, 100% offline (usa a voz em português nativa do Windows no pacote portátil).
- **Roda com ou sem placa de vídeo:** usa a placa NVIDIA quando disponível e troca automaticamente para um modelo leve em **CPU + RAM** (`0 MiB` na GPU) quando o computador não tem GPU dedicada ou quando a placa está ocupada por outro trabalho pesado.
- **Resume o dia:** agenda, e-mails importantes e avisos.
- **Encontra informações nos seus documentos** por um índice local (somente leitura, sem copiar arquivos e sem baixar arquivos que estão só na nuvem do OneDrive).
- **Perfil 100% seu:** na primeira abertura, você informa seu nome, sua cidade, suas pastas e palavras protegidas direto no painel (**Você e suas pastas**).
- **Passa tarefas** ao Claude Code, ao Antigravity ou ao ChatGPT. Nada sai do computador antes de você tocar em **Aprovar** (com alerta extra se você optar por liberar alguma pasta pessoal).
- **Painel local** (`LILO Assistente.exe`) que liga o servidor sozinho, mostra o estado de cada parte e guarda as integrações com segurança.

## Como instalar em outro computador (Windows 10 ou 11 · 64 bits)

Não é necessário instalar Python, Miniforge, pip nem Docker para usar no PC ou no celular.

1. Baixe `LILO_Assistente_Pessoal_<versao>_win64.zip` na aba **Releases** e extraia para uma pasta (por exemplo, `C:\LILO Assistente Pessoal`).
2. Instale o [Ollama](https://ollama.com) (gratuito) e baixe um modelo local no PowerShell:
   - **Sem placa NVIDIA dedicada (ou modo leve em CPU + RAM):** `ollama pull qwen3.5:2b`
   - **Com placa NVIDIA de 8 a 12 GB:** `ollama pull qwen3.5:9b` *(opcional: baixe também `qwen3.5:2b` para respostas rápidas na CPU quando a GPU estiver ocupada)*
3. Dê duplo clique em **`LILO Assistente.exe`** (roda por usuário, sem pedir administrador).
4. No painel que abrir, configure seu nome, sua cidade e suas pastas em **Você e suas pastas**.

## O que é preciso

| Item | Obrigatório? | Para quê |
|---|---|---|
| Windows 10 ou 11 de 64 bits | Sim | rodar `LILO Assistente.exe` (já embute Python e bibliotecas) |
| [Ollama](https://ollama.com), gratuito | Sim | rodar o modelo de IA localmente no seu computador |
| Placa de vídeo NVIDIA (8–12 GB) | Não (opcional) | respostas mais rápidas em modelos 9B; sem ela, roda em CPU + RAM com `qwen3.5:2b` |
| [Tailscale](https://tailscale.com) | Não (opcional) | usar no celular (app `/app` e Atalho de voz) por uma rede privada só sua |
| Claude Code, Antigravity ou chave OpenAI | Não (opcional) | delegar tarefas com aprovação manual |
| Home Assistant (Docker) + Amazon Echo | Não (opcional) | apenas se quiser avisos falados proativamente pela Alexa |

> **Nota:** o LILO Assistente Pessoal é independente do [LILO (Platform_LILO_IA)](https://github.com/luizdione/Platform_LILO_IA) — não é preciso instalar o LILO científico para usar o assistente pessoal.

## O que sai do seu computador

As conversas, o índice e os seus documentos ficam na sua máquina. Só saem dela:

- **Pesquisa na internet:** apenas o texto da pesquisa, quando a pergunta pede informação pública (clima, cotações, notícias, conhecimento geral).
- **Tarefas que você aprovou:** o pedido e, no Claude Code, trechos dos arquivos lidos na pasta aprovada, para o serviço escolhido.
- **E-mail e agenda, se você ligar:** leitura somente-leitura da sua conta, sem alterar nada nela.
- **Alexa, se você ligar:** o texto falado passa pela Amazon (com redação automática de dados sensíveis).

O **modo isolado** (`MODO_AIRGAP_TOTAL=true`) desliga pesquisa web, tarefas em nuvem e Alexa de uma só vez.

## Licença

Gratuito para uso não comercial (pesquisa, ensino, uso pessoal, instituições públicas e sem fins lucrativos), sob a licença **PolyForm Strict License 1.0.0** — a mesma licença guarda-chuva do ecossistema LILO ([Platform_LILO_IA](https://github.com/luizdione/Platform_LILO_IA)). Não é permitido redistribuir cópias, modificar, criar obras derivadas nem usar comercialmente. Texto completo: [LICENSE](LICENSE).

As licenças das bibliotecas de terceiros embutidas no pacote compilado acompanham a pasta `licencas\` dentro do `.zip` (nenhum componente GPL/AGPL é redistribuído no pacote).

Required Notice: Copyright Luiz Dione Barbosa De-Melo (https://github.com/luizdione/Software_LILO_assistente_pessoal)

Produto independente, sem vínculo com as empresas citadas. As marcas pertencem a seus donos e indicam apenas compatibilidade.

Autor: Luiz Dione Barbosa De-Melo
