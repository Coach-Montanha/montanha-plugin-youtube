# Política de segurança

## Reportar uma vulnerabilidade

Não abra uma issue pública com os detalhes. Abra um **GitHub Security Advisory** neste repositório (aba Security) ou contate o mantenedor (@Coach-Montanha) descrevendo o problema, o impacto e, se possível, como reproduzir.

## Regras

- Nunca commite chaves de API, tokens, senhas ou credenciais.
- Este plugin só faz requisições à API InnerTube do YouTube e ao host Spotube; não adicione novos destinos de rede sem revisão.
- Dependências são gerenciadas pelo catálogo de versões (`gradle/libs.versions.toml`); atualizações de dependência devem passar por `./gradlew :spotube_plugin_youtube_music:check`.
