# Changelog

Todas as mudanças relevantes nas especificações são registradas aqui. O formato segue o [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e o versionamento segue o [SemVer](https://semver.org/lang/pt-BR/) (ver [README](README.md#versionamento)).

## [Não publicado]

## [1.0.4] - 2026-11-22

### Corrigido

- `dss.yaml`: a resposta `403` de `updateOperationalIntentReference` e `deleteOperationalIntentReference` inclui o
  caso em que o `sub` do token não é o `manager` da referência (regra já descrita em "Autenticação").

## [1.0.3] - 2026-11-22

### Corrigido

- `dss.yaml`, `sw-uss.yaml`, `sw-uss-homologacao.yaml`, `gerenciador-constraints.yaml`, `provedor-zona-utm.yaml`:
  as altitudes `W84` dos exemplos ficam acima do terreno de São Paulo (cerca de 760 m `W84`); antes começavam em 0 m,
  abaixo do solo.

## [1.0.0] - 2026-11-04

### Adicionado

- `token.yaml`: Token API (emissão de tokens JWT e JWKS).
- `dss.yaml`: DSS (Discovery and Synchronization Service).
- `sw-uss.yaml`: endpoints que todo SW-USS expõe aos demais participantes.
- `sw-uss-homologacao.yaml`: interfaces de teste da homologação (Flight Planning, Remote ID Injection, Versioning).
- `gerenciador-constraints.yaml`: SW-USS Gerenciador de Constraints.
- `provedor-zona-utm.yaml`: Provedor de Zona UTM.
- `provedor-altitude-terreno.yaml`: Provedor de Altitude de Terreno.

[Não publicado]: https://github.com/dp-icea/openapi/compare/v1.0.4...HEAD
[1.0.4]: https://github.com/dp-icea/openapi/releases/tag/v1.0.4
[1.0.3]: https://github.com/dp-icea/openapi/releases/tag/v1.0.3
[1.0.0]: https://github.com/dp-icea/openapi/releases/tag/v1.0.0
