# Netflix Clone TV - Android TV

Este projeto é uma recriação da interface do aplicativo Netflix para Android TV, baseada na análise de engenharia reversa do APK original.

## Tecnologias Utilizadas
- **Jetpack Compose**: Framework moderno de UI declarativa.
- **Android TV SDK**: Bibliotecas específicas para TV (`androidx.tv`).
- **Kotlin**: Linguagem principal.

## Como Executar
1. Abra a pasta `NetflixCloneTV` no **Android Studio**.
2. Conecte um emulador de Android TV ou seu dispositivo físico.
3. Clique em "Run" para compilar e instalar o aplicativo.

## Estrutura Baseada na Engenharia Reversa
- **Starcourt**: Nome interno do módulo de UI da Netflix (usamos Compose para replicar).
- **Vepp**: Módulo de partículas/efeitos visuais.
- **API GraphQL**: O app original se comunica via `android.prod.cloud.netflix.com/graphql`.

## Próximos Passos
Para tornar o app funcional, você precisará implementar a camada de rede para buscar dados de um backend real ou mockado.