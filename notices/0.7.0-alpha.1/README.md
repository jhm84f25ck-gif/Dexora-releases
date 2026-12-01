# Dexora 0.7.0-alpha.1 — notices de distribution

Dexora est un projet indépendant, non affilié à Nintendo, Game Freak, Creatures ou The Pokémon Company. Le code Dexora de cette préversion est proposé sous GPL-3.0-or-later. Les sources exactes, extraites du binaire distribué, sont à joindre à la release sous le nom Dexora-0.7.0-alpha.1-sources.zip (inclut COPYING et instructions de compilation).

## Dépendances embarquées

- PKHeX.Core 26.10.18, Kaphotics et contributeurs, GPL-3.0-or-later. [Sources de la version exacte](https://github.com/kwsch/PKHeX/archive/refs/tags/26.10.18.tar.gz) ; [release amont](https://github.com/kwsch/PKHeX/releases/tag/26.10.18) ; [paquet NuGet](https://www.nuget.org/packages/PKHeX.Core/26.10.18) ; [licence](PKHeX-LICENSE.md). Aucun changement apporté aux sources de PKHeX.Core.
- .NET runtime 10.0.15 (macOS ARM64), Microsoft et contributeurs. [Sources](https://github.com/dotnet/runtime/tree/v10.0.15), [licence du projet](dotnet-LICENSE.txt), [notices amont](dotnet-THIRD-PARTY-NOTICES.txt), [termes de distribution du programme d'installation Microsoft](dotnet-installer-LICENSE-MSFT.txt), [notices du programme d'installation](dotnet-installer-THIRD-PARTY-NOTICES.txt), [paquet runtime ARM64](https://www.nuget.org/packages/Microsoft.NETCore.App.Runtime.osx-arm64/10.0.15). Les fichiers LICENSE.TXT et THIRD-PARTY-NOTICES.TXT du paquet runtime effectivement restauré sur le Mac ont été comparés aux fichiers amont publiés ici : identité octet pour octet confirmée par leurs identifiants de blobs Git. SHA-256 du fichier de licence : `cfc21f5e8bd655ae997eec916138b707b1d290b83272c02a95c9f821b8c87310` ; SHA-256 des notices : `66f1d4e44973185519bb4aa8a9718eb22fc7af2cc532e3ae9cfc4c127ee7fc54`. Les textes du programme d’installation Microsoft sont fournis en complément.
- Sparkle 2.10.1, [sources](https://github.com/sparkle-project/Sparkle/tree/2.10.1), [licence et notices](Sparkle-LICENSE.txt).

Les illustrations chargées facultativement depuis PokeAPI/sprites appartiennent à leurs titulaires ; aucun droit d'exploitation commerciale n'est accordé par ce projet. Aucun jeu, sauvegarde ou visuel officiel n'est distribué dans l'archive.

## Vérification de l'archive de référence

SHA-256 : `0ce2355309d86b06e163cc28e66a425bbee8c516b7970433d28ccb73be985ca5` ; taille : 40330165 octets. L'archive des sources correspondantes a pour SHA-256 `ae0e878bbe73acb692f5bc19f12d13dac6c315e9e87ae881107b96adfdaf0c1a`.
