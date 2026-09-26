# Solução de problemas

### Nenhuma música aparece
- Confira se a permissão **Música e áudio** está liberada (*Configurações do Android → Apps → SongV → Permissões*).
- O SongV procura na pasta **Music** por padrão. Se suas músicas estão em *Download* ou em outra pasta, vá em **Configurações → Biblioteca → Pasta das músicas** e escolha a pasta (ou **Todas as pastas**).
- Arquivos recém-copiados podem demorar alguns segundos para o Android indexar. Toque em **Atualizar**.
- Áudios com menos de 30 s ficam ocultos; desligue **Ignorar áudios curtos** se precisar deles.

### Uma faixa não mostra letra
- Verifique se o MP3 tem `SYLT` ou `USLT` (veja [[Formato das tags ID3|Formato-das-tags-ID3]]).
- Use **Buscar letra online** ou **Importar arquivo .lrc** ([[Letras e legendas|Letras-e-legendas]]).
- Arquivos `.lrc` ao lado da música normalmente não podem ser lidos no Android 11+ por restrição do sistema — importe o arquivo pelo app.

### A letra está adiantada ou atrasada
Na tela de letra, toque em **Sincronia** e ajuste em passos de 0,25 s. O ajuste vale só para aquela faixa.

### A busca online encontrou a letra errada
**⋯ → Buscar outra versão online**, ou **⋯ → Voltar para a letra do arquivo**. Títulos com informações extras ("ao vivo", "versão acústica") podem confundir a busca.

### A tradução não aparece
- A tradução precisa de internet **na primeira vez** para cada letra/idioma.
- Se aparecer "A letra já está em …", troque o idioma de destino.
- Se o serviço recusar (muitas traduções seguidas), a mensagem oferece **Tentar de novo**.

### A capa aparece genérica ("capa gerada")
O arquivo não tem imagem embutida. Adicione a capa com um editor de tags (como o próprio agente, Mp3tag ou similar) e toque em **Atualizar**.

### Uma faixa aparece num "álbum" estranho ou separada do álbum
Os álbuns vêm das tags `TALB` e `TPE2`. Faixas do mesmo álbum com artista do álbum diferente (ou em pastas diferentes, quando não há `TPE2`) formam álbuns separados. Veja [[Capas do álbum|Capas-do-álbum]].

### A música para quando a tela desliga
Alguns fabricantes encerram apps em segundo plano. Em *Configurações do Android → Bateria*, deixe o SongV **sem restrições**.

### A notificação não aparece
No Android 13+, libere **Notificações** para o SongV. A reprodução funciona mesmo sem ela.

### Não consigo instalar uma atualização por cima
O APK precisa ter a mesma assinatura da versão instalada. Versões compiladas no Android Studio (debug) e as das Releases têm assinaturas diferentes: desinstale a anterior antes.
