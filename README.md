# LCE - Old Mods Release

Repositório de versões legadas de mods do Conan Exiles para servidores que utilizam o ConanLauncher.

## Estrutura

Cada pasta corresponde ao Workshop ID do mod. Dentro há o arquivo `.pak` da versão legada.

| Workshop ID | Mod | Arquivo |
|---|---|---|
| 863041645 | 3rd Camera Distance | 3rdCamDist.pak |
| 864199675 | Pickup+ | Pickup+.pak |

## Como funciona

O ConanLauncher baixa automaticamente a versão legada do mod via GitHub Releases quando o servidor está configurado para isso, sem usar o SteamCMD para esses mods específicos.

## Adicionando novos mods legados

1. Crie uma nova pasta com o Workshop ID do mod
2. Coloque o `.pak` dentro
3. Crie um novo Release e faça upload do `.pak` como asset
4. Configure a `GitHubReleaseAssetUrl` no servidor no launcher
