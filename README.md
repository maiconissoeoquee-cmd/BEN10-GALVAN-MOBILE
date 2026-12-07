# BEN 10: GALVAN — jogo Android combinado

**Versão:** v0.0.9  
**Plataforma:** Android NativeActivity · C++20 · OpenGL ES 3.0  
**ABI:** arm64-v8a · **NDK:** 27.2.12479018

Este é **um único jogo combinado**. Não existem uma edição separada do XLR8 e outra edição completa.

## O que fica no jogo

- Motor GALVAN, cidade, Ben, Omnitrix e o catálogo de 22 formas.
- Os 21 pacotes de modelos alienígenas disponíveis, seus dados e o fluxo de transformação.
- Parâmetros básicos de corpo/movimento e animações procedurais dos aliens.
- **Somente XLR8 tem poderes especiais ativos nesta versão:** A (Arrancada Supersônica), U (Ciclone Kinecelerano) e K (combo de três golpes).
- Nos outros aliens, os poderes ficam desativados por enquanto; seus modelos e transformações permanecem.
- Chamas continua como placeholder porque o modelo original ainda não foi fornecido.

O projeto preserva o pacote de Ben e os assets CC0/CC BY com suas atribuições. Os rigs e animações alienígenas continuam procedurais/heurísticos e precisam de revisão artística.

## Gerar o APK

1. Anexe à release **v0.0.9** o arquivo `BEN10_GALVAN_v009_ANDROID_BUILD.zip`.
2. Execute **Actions → Build GALVAN Android APK**.
3. O workflow valida o pacote, configura JDK 17 / SDK 35 / NDK 27.2.12479018, compila arm64-v8a e verifica o APK.
4. Quando a execução terminar com sucesso, o APK e o SHA-256 serão anexados à release e guardados como artefato do Actions.

**Status:** código-fonte e pacote Android preparados; o APK só será considerado pronto após o workflow terminar com sucesso. Ainda não há validação física no Galaxy A51.

## Validação já executada no núcleo

- C++20 Release: aprovado.
- CTest: 1/1 agregado; 16 grupos aprovados.
- Debug com ASan/UBSan: CTest 1/1 aprovado.
- 21 pacotes GVM1 dos aliens e dependências essenciais da cidade verificados.
- Teste de regra: catálogo preserva 22 formas e apenas XLR8 possui poderes especiais.

Relatórios e escopo estão em `docs/TEST_REPORT_V009.md` e `docs/POWERS_SCOPE_V009.md`.
