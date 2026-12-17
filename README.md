# Vorru Audio Stem System

Separador de vocais e instrumental (stems) para DJs, parte do ecossistema **Vorru Audio**. Gera os arquivos `.vocals` e `.inst` alinhados ao relógio do Mixxx / Vorru Audio DJ System.

## Baixar e instalar (Windows 10/11 64-bit)

### [⬇ Baixar o instalador mais recente](https://github.com/vorru-audio/vorru-stem-updates/releases/latest/download/VorruAudioStemSystem-Setup.exe)

Ou acesse a [página de releases](https://github.com/vorru-audio/vorru-stem-updates/releases/latest).

1. Execute `VorruAudioStemSystem-Setup.exe` e siga o instalador.
2. Abra o **Vorru Audio Stem System**.
3. Na primeira execução, clique em **Install** na seção **Runtime** para baixar o motor de separação (demucs + PyTorch, ~1,5 GB). É necessária conexão com a internet.
4. Escolha **Rekordbox XML** (playlist + pendrive) ou **Folder** (inclusive subpastas), selecione o modelo e clique em **Generate Stems**.

## Atualizações automáticas

O aplicativo consulta este repositório através do `latest.json` da última release, compara a versão, baixa o instalador novo com verificação **SHA-256**, instala em modo silencioso e reabre já atualizado. O link **GitHub / Downloads** e o botão **Check for updates** ficam visíveis na janela do programa.

## Recursos

- Alinhamento exato dos stems com a faixa principal (0 amostra de defasagem no relógio do Mixxx)
- Stems em MP3 até 48 kHz e em FLAC na taxa nativa para fontes acima de 48 kHz
- Saída na pasta `STEMS` (ou pasta escolhida), com modo recursivo e subpastas
- Suporte a stems parciais e nomes de arquivo ligeiramente diferentes
- Modelos `htdemucs` (mais rápido) e `htdemucs_ft` (melhor qualidade)
- Opção de bitrate: 320, 256, 192 ou 128 kbps
- Reparo de stems antigos desalinhados

## Requisitos

- Windows 10/11 64-bit
- Internet na primeira execução (download do runtime e dos modelos)
- Espaço em disco (~1,5 GB para o runtime + modelos)
- GPU NVIDIA opcional (CUDA) para acelerar a separação

## Suporte

Abra uma issue em <https://github.com/vorru-audio/vorru-stem-updates/issues>.
