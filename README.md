# Exploration — Emissora TV v5.8 (Expansão Estúdios) (APK via GitHub Actions)

Este pacote contém o projeto Android completo pronto para gerar o arquivo `.apk` instalável automaticamente usando o **GitHub Actions** (sem precisar de PC ou Android Studio).

## Como gerar seu APK pelo celular

1. Crie um repositório novo no **GitHub** (pode ser público ou privado).
2. Extraia este `.zip` no celular e envie todos os arquivos e pastas mantendo a estrutura (especialmente `.github/workflows/build-apk.yml` e `app/src/main/assets/index.html`).
   - Dica: se usar o navegador no modo "Para computador", você pode arrastar/enviar os arquivos direto em **Add file -> Upload files**, ou usar um app Git no celular (como Termux / GitJournal / Spck).
3. Assim que enviar os arquivos para a branch `main` (ou `master`), abra a aba **Actions** do repositório.
4. O workflow **Compilar APK - Exploration Emissora TV** começará automaticamente (também pode ser disparado manualmente clicando em **Run workflow**).
5. Quando ficar verde (cerca de 1 a 2 minutos), entre na execução concluída, role até **Artifacts** e baixe **Exploration-Emissora-TV-v5.8 (Expansão Estúdios)-APK**.
6. Extraia o arquivo baixado e toque em `app-debug.apk` para instalar no Android.

## Recursos do APK
- Tela cheia imersiva travada na horizontal (`sensorLandscape`).
- Tela sempre acesa enquanto joga.
- `IndexedDB` e `localStorage` estáveis via `WebViewAssetLoader`.
- Seletor nativo da galeria/arquivos para colocar imagens nos painéis LED e bancadas.
- Exportação de backup `.json` direto para a pasta **Downloads**.
- Botão **Voltar** do Android fecha menus/telas do jogo e pede confirmação dupla para sair.
