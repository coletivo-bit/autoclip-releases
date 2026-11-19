# BIT AutoClip — Releases

Editor de vídeos com IA que identifica automaticamente os melhores momentos de vídeos longos e os
transforma em clipes curtos para TikTok, Instagram Reels e YouTube Shorts. Gratuito, roda no seu
computador, sem contas e sem marca d’água.

Este repositório guarda **apenas os instaladores** publicados pelo [Coletivo BIT](https://www.coletivobit.com).
Apresentação completa, requisitos e passo a passo: **[coletivobit.com/apps/autoclip](https://www.coletivobit.com/apps/autoclip)**.

## Baixar

Abra a **[última versão](https://github.com/coletivo-bit/autoclip-releases/releases/latest)** e
baixe o arquivo do seu sistema:

| Sistema | Arquivo |
|---|---|
| Windows 10/11 (64 bits) | `AutoClip-<versão>-setup.exe` |
| Linux 64 bits (Ubuntu 22.04, Debian 12, Fedora 35 ou mais novos) | `AutoClip-<versão>-x86_64.AppImage` |

- **Windows:** execute o instalador. Se aparecer “O Windows protegeu o computador”, clique em
  “Mais informações” → “Executar assim mesmo” (o instalador ainda não tem assinatura de código).
- **Linux:** dê permissão de execução ao arquivo (Propriedades → Permissões → “Permitir executar
  como programa”) e dê dois cliques. Guarde-o numa pasta fixa, como `~/Aplicativos`.

Na primeira execução, o AutoClip baixa os modelos de IA (cerca de 3 GB, uma única vez). Depois
disso, funciona sem internet. Seus vídeos, cortes e configurações ficam no seu computador e são
mantidos em atualizações e desinstalações.

## Conferir o download

Cada release lista o SHA-256 de cada arquivo. Para conferir:

```bash
sha256sum AutoClip-*-x86_64.AppImage                          # Linux
```

```powershell
Get-FileHash .\AutoClip-*-setup.exe -Algorithm SHA256         # Windows (PowerShell)
```

## Atualizações

O AutoClip avisa quando há uma versão nova e se atualiza com um clique. Cada release traz um
manifesto (`latest.json` e `latest.json.sig`) **assinado digitalmente** pelo coletivo (Ed25519),
lido em `releases/latest/download/latest.json` pelo app e pela página do portal; o app só aceita
manifestos com a assinatura correta e só instala arquivos cujo SHA-256 confere com o manifesto.
A verificação consulta apenas qual é a versão mais recente — nada sobre você ou seus vídeos é
enviado — e pode ser desligada em Configurações → Atualizações.

## Licenças e componentes de terceiros

O BIT AutoClip é um fork do [AutoClip](https://github.com/artbyjazi/autoclip), de Jad Ghazi,
distribuído sob a licença MIT. Os instaladores incluem ou baixam:

| Componente | Como chega ao usuário | Licença |
|---|---|---|
| AutoClip (projeto original e este fork) | incluído | MIT |
| [FFmpeg](https://ffmpeg.org) (build estática de [BtbN/FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds), com libx264 e libass) | incluído | GPL v3 — ver abaixo |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | incluído | MIT |
| Python e bibliotecas Python | incluído | licenças de cada projeto |
| [Qwen3](https://huggingface.co/Qwen) 4B Instruct / 1.7B (GGUF) | baixado na 1ª execução | Apache-2.0 |
| [Whisper](https://huggingface.co/Systran) (CTranslate2) | baixado na 1ª execução | MIT |
| MediaPipe Face Landmarker | baixado na 1ª execução | Apache-2.0 |

### Código-fonte do FFmpeg (GPL)

O FFmpeg incluído nos instaladores é distribuído sob a GPL v3, cujo texto acompanha os binários
(`ffmpeg/LICENSE.txt` dentro do aplicativo). **Cada release traz, entre os arquivos para download,
o código-fonte do FFmpeg incluído e os scripts usados para compilá-lo**
(`ffmpeg-*-source.tar.gz` e `ffmpeg-builds-*-scripts.tar.gz`). Na versão 0.1.0, também disponíveis
nos repositórios originais:

- FFmpeg `n8.1.3-35-gf1acb0a266`: <https://github.com/FFmpeg/FFmpeg/tree/f1acb0a266>
- Scripts de build usados (BtbN, `autobuild-2026-11-17-12-40`):
  <https://github.com/BtbN/FFmpeg-Builds/tree/autobuild-2026-11-17-12-40>

As notas de cada release indicam a versão do FFmpeg incluída.

## Problemas e sugestões

Fale com o coletivo pelos canais indicados em [coletivobit.com](https://www.coletivobit.com).
Ao relatar um erro, anexe o conteúdo de **Registros** (rodapé do AutoClip → Registros → Copiar).
