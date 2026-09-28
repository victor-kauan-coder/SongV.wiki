# SongV no computador

O SongV também roda no **Windows**, como um player completo — e conversa com o celular pela rede local, **sem precisar de internet**.

## O que ele faz

- **Toca as músicas do computador**: a pasta Música (ou outra que você escolher), com capas, letras sincronizadas (SYLT embutido ou `.lrc` ao lado da música), busca sem acentos, álbuns, artistas, aleatório e repetir.
- **Toca as músicas do celular**: com o celular conectado, **Sua biblioteca** ganha os chips *Computador* e o nome do celular — é só trocar para ver e tocar as faixas dele. Capas, letras e o arquivo original vêm pela rede, cifrados.
- **E o contrário também**: no celular, a **Biblioteca** ganha uma aba com o nome do computador, com as músicas dele para tocar ali mesmo, pelo Wi-Fi — sem copiar arquivos.
- **Serve de saída de som para o celular**: no player do celular, **Tocar em…** › o nome do computador. O som sai no computador, com a capa e a letra (e a tradução) na tela grande. O celular continua no controle — play, fila, fone Bluetooth, timer — e volta a tocar nele mesmo sem parar a música.
- **Mesmas personalizações do app**: cor de destaque, cor do fundo e os estilos Atual, Opaco, Fosco, Metálico e Vidro.

## Instalar

1. Baixe o `SongV-Setup-*.exe` na [página de versões](https://github.com/victor-kauan-coder/SongV/releases/latest).
2. Instale (não precisa de administrador) e abra o **SongV**.
3. Se o Windows perguntar sobre acesso à rede, permita em **redes privadas**.

## Ligar ao celular (uma vez)

1. No computador: clique no botão do celular no topo (ou menu **•••** › *Conectar um celular*) e em **Parear um celular** (fica aberto por 3 minutos).
2. No celular: **Configurações › Computador**, ligue **Conectar ao computador** e toque no computador que aparecer — ou em **Adicionar pelo endereço** e digite o endereço mostrado no computador.
3. Os dois mostram o **mesmo código de 6 dígitos**. Confira e confirme nos dois.

Depois disso o celular reconecta sozinho quando você abre o app. Em **Configurações › Computador** dá para conectar, desconectar e esquecer computadores; no computador, em **Configurações › Celular**, dá para esquecer celulares.

## Sem internet

- Os dois só precisam estar **na mesma rede**: um Wi-Fi sem internet funciona.
- **Roteador do celular (hotspot):** conecte o computador ao hotspot. Se o celular não achar o computador sozinho, em **Tocar em…** use **Adicionar pelo endereço** e digite o IP:porta mostrado em **Configurações › Celular** no computador.

## Segurança

Tudo o que passa entre os dois — comandos, biblioteca, capas, letras e áudio — vai cifrado com **AES-256-GCM**. O pareamento usa troca de chaves **ECDH P-256** com compromisso e um código de 6 dígitos comparado por você, o que impede que um aparelho no meio da rede se passe por um dos dois. As chaves ficam no **Keystore do Android** e no **Gerenciador de Credenciais do Windows**. O computador só pode pedir faixas da biblioteca do app, e o que vem do celular fica apenas na memória. Detalhes técnicos em [docs/desktop.md](https://github.com/victor-kauan-coder/SongV/blob/main/docs/desktop.md).

## Problemas comuns

| Sintoma | O que fazer |
|---|---|
| O computador não aparece em **Tocar em…** | Confira se os dois estão na mesma rede e o SongV está aberto no computador; use **Adicionar pelo endereço**. |
| "No computador, clique em Parear" | O computador só aceita celulares novos nos 3 minutos depois de clicar em **Parear**. |
| "Não reconhece mais este celular" | O par foi esquecido no computador: pareie de novo. |
| Não conecta de jeito nenhum | Permita o SongV no Firewall do Windows em redes privadas (Configurações do Windows › Privacidade e segurança › Firewall). |
