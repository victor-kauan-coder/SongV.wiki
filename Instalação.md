# Instalação

## 1. Baixar

Na página de [Releases](https://github.com/victor-kauan-coder/SongV/releases/latest), baixe o arquivo **`SongV-<versão>.apk`**.

## 2. Instalar

1. Abra o APK baixado (pela notificação do navegador ou pelo app *Arquivos*).
2. Se o Android avisar sobre "fontes desconhecidas", toque em **Configurações** e ative **Permitir desta fonte** para o app que você usou para abrir o arquivo.
3. Toque em **Instalar**.

> Requer **Android 8.0 (Oreo)** ou mais recente. As próximas versões destas Releases podem ser instaladas por cima, sem perder favoritas, playlists e letras salvas (mesma assinatura).
>
> Vindo da versão 1.0 compilada no Android Studio? Ela usava outra assinatura: desinstale-a antes. Favoritas e playlists antigas são migradas automaticamente quando os dados são mantidos (atualização pelo Android Studio).

## 3. Colocar as músicas

O SongV lê as músicas que já estão no aparelho. Por padrão ele procura na pasta **Music** — é onde o agente salva os MP3.

- Copie os arquivos para `Armazenamento interno/Music` (subpastas são aceitas).
- Para usar outra pasta, vá em **Configurações → Biblioteca → Pasta das músicas** e escolha uma das pastas detectadas, ou **Todas as pastas**.
- Depois de copiar arquivos novos, toque em **Atualizar** na tela Início (ou nas configurações).

**Formatos:** MP3 com leitura completa das tags (capa, letra sincronizada, álbum, faixa). M4A, FLAC, OGG e os demais formatos suportados pelo Android também tocam, com título, artista, álbum e capa vindos do sistema.

## 4. Permissões

| Permissão | Por quê |
|---|---|
| **Música e áudio** | ler os arquivos da biblioteca. Sem ela o app não encontra nada. |
| **Notificações** (Android 13+) | mostrar os controles de mídia na notificação e na tela de bloqueio. Opcional. |
| Internet | só para **buscar letra** e **traduzir**, e só quando você pede. |

Se você negou a permissão de áudio de vez, a primeira tela oferece **Abrir configurações** para liberar manualmente em *Permissões → Música e áudio*.
