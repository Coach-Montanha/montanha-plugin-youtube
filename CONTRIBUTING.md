# Como contribuir

## Fluxo

1. Crie uma branch a partir da `main` (`docs/...`, `fix/...` ou `feat/...`).
2. Faça commits pequenos e descritivos, em pt-BR ou inglês.
3. Antes de abrir o PR, rode `./gradlew :spotube_plugin_youtube_music:check` e só envie com o build verde.
4. Abra o PR para a `main` descrevendo o que mudou e como foi testado. **Não mergeie direto na `main`.**

## Regras

- Não commite chaves, tokens ou credenciais — veja [SECURITY.md](SECURITY.md).
- Não altere `plugin.json` (capacidades do plugin) sem explicar o motivo no PR.
- Siga a arquitetura descrita em [AGENTS.md](AGENTS.md) (módulo único, `commonMain` para lógica compartilhada, `jsMain` só para o bootstrap Zipline).
- Mudanças de comportamento nas APIs `MetadataUserAPI`/`MetadataTrackAPI` devem vir acompanhadas de teste.
