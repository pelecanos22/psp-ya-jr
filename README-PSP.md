# YA JR Speed Garotos 2 — port nativo para PSP

Este diretório contém uma adaptação nativa em C usando PSPDEV/PSPSDK e GU. **Ele não executa o `index.html` nem o Three.js**: o HTML original permanece intacto no repositório como projeto separado/referência. A versão PSP usa `main.c`, `tracks.h` e `net.c`.

## Gerar o EBOOT pelo GitHub

1. Crie um repositório novo no GitHub (não use o repositório do HTML).
2. Envie todos os arquivos desta pasta para a raiz do repositório novo, incluindo a pasta `.github`.
3. Abra a aba **Actions** e selecione **Build EBOOT PSP**. Também haverá compilação automática a cada push em `main` ou `master`.
4. Abra a execução concluída e baixe o artefato `YAJR-PSP-...`, ou abra **Releases** e baixe `YAJR-PSP.zip` da release `psp-latest`.
5. Extraia o ZIP. Ele contém `PSP/GAME/YAJR/EBOOT.PBP`.

## Instalar no PSP 3001

Copie a pasta `PSP` do ZIP para a raiz do Memory Stick. O caminho final deve ser `ms0:/PSP/GAME/YAJR/EBOOT.PBP`. No PSP, entre em **Jogo → Memory Stick** e abra YA JR Speed Garotos 2. O PSP precisa estar com CFW compatível com homebrew.

O jogo cria `save.dat` na própria pasta quando salvar o progresso. Não apague esse arquivo se quiser manter o save.

## Controles

- X: acelerar/confirmar
- Quadrado: frear/ré
- Círculo: nitro/voltar
- Direcional/analógico: dirigir e navegar
- SELECT: alternar câmera durante corrida
- START: pausar/iniciar
- L/R: trocar piloto na garagem

## Observações importantes

- O `index.html` é o jogo web original e não é o executável usado pelo EBOOT. Para rodar o jogo HTML original no PSP seria necessário um navegador/engine compatível, que este projeto não implementa.
- O atualizador Wi-Fi existente em `net.c` usa HTTPS sem validar certificados. Por segurança, não habilite atualização automática em redes não confiáveis; a compilação e instalação manual pelo ZIP não dependem desse atualizador.
- O workflow publica uma release `psp-latest` e substitui a anterior a cada build bem-sucedida.
