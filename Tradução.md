# Tradução

<img src="https://raw.githubusercontent.com/victor-kauan-coder/SongV/main/docs/imagens/telas/letra-coreano.png" width="260" align="right" alt="Letra coreana com romanização e tradução">

A tradução aparece **linha a linha, logo abaixo do original**, como uma legenda bilíngue. Para idiomas que não usam o alfabeto latino, o SongV também mostra a **pronúncia (romanização)** entre o original e a tradução.

## Como ligar

1. Abra a letra da faixa (tecla **Letra** no player).
2. Toque em **Traduzir** e escolha o idioma.

A tradução **continua ligada nas próximas faixas**: toda faixa com letra já abre traduzida. Para desligar, toque no botão do idioma (laranja) e desative **Traduzir as letras**.

<br clear="right">

## Opções

<img src="https://raw.githubusercontent.com/victor-kauan-coder/SongV/main/docs/imagens/telas/traducao-opcoes.png" width="240" align="right" alt="Opções de tradução">

- **Traduzir para** — 16 idiomas: português, inglês, espanhol, francês, italiano, alemão, japonês, coreano, chinês, russo, árabe, hindi, turco, holandês, polonês e sueco. O padrão é o idioma do celular.
- **Como mostrar** — *Original + tradução* ou *Só a tradução* (o original fica pequeno, embaixo).
- **Mostrar pronúncia** — romanização para coreano, japonês, chinês, russo, árabe…
- Se a letra **já está no idioma escolhido**, o app avisa em vez de repetir a mesma linha.
- Linhas iguais ao original (nomes, "yeah", "oh") não ganham legenda repetida.

<br clear="right">

## Como funciona

- O app usa o endpoint público do **Google Tradutor**. A letra vai **em blocos**, com as quebras de linha preservadas, então uma letra inteira costuma sair em **uma única requisição**. (A versão 1.0 fazia uma requisição por linha, todas em paralelo, e o serviço bloqueava.)
- Se um bloco voltar desalinhado, só ele é refeito linha a linha, com no máximo 3 requisições simultâneas e novas tentativas em caso de limite de taxa (HTTP 429).
- Cada tradução fica **salva no aparelho**, por idioma e por conteúdo da letra: reabrir a faixa — mesmo offline — não consome internet.
- Sem internet, a letra original continua disponível e o app avisa com uma mensagem discreta.

> Tradução automática pode errar gírias e duplos sentidos. Use como apoio para entender a música.
