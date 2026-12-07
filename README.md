# BEN 10: GALVAN — Mobile XLR8

**Versão de trabalho:** v0.0.8 — XLR8 supersônico  
**Plataforma:** Android NativeActivity / C++20 / OpenGL ES 3.0  
**ABI de compilação:** arm64-v8a

Este repositório foi criado separado dos repositórios antigos. Ele é o ponto limpo para a iteração v0.0.8; não substitui nem altera as versões anteriores.

## O que mudou na v0.0.8

A nova mecânica é exclusiva do XLR8. As outras formas mantêm movimento e poderes da versão v0.0.7.

- Aceleração progressiva, velocidade de cruzeiro e turbo de curta duração.
- Inércia, frenagem ao contraesterçar e direção mais estável em alta velocidade.
- Corrida assistida na parede ao saltar próximo a uma fachada lateral.
- **A:** Arrancada Supersônica.
- **U:** Ciclone Kinecelerano.
- **K:** combo de três golpes rápidos.
- Velocímetro, efeitos residuais, HUD de turbo/obstáculo/escalada e câmera adaptativa.

A corrida sobre água, câmera lenta, eletricidade estática e combate com garras ainda não estão implementados. O wall-run usa as caixas de colisão atuais e precisa de inspeção visual em aparelho.

## Fonte e build Android

O pacote-fonte completo esperado na release `v0.0.8` é:

`BEN10_GALVAN_MOTOR3D_v008_XLR8_SPEED.zip`

O workflow **Build GALVAN Android APK** baixa o pacote da release, valida o ZIP, localiza o projeto Gradle, instala JDK/SDK/NDK, compila `assembleDebug`, valida a assinatura e a biblioteca `arm64-v8a`. Se passar, o APK será anexado à mesma release e guardado também como artefato do Actions.

**Importante:** a release pode existir antes do APK. Só considere o APK pronto quando o workflow terminar com sucesso e o arquivo `galvan-v0.0.8-debug-arm64.apk` aparecer nos assets da release.

## Testes de núcleo já realizados

- C++20 Release: aprovado.
- CTest: 1/1 agregado; 16 grupos aprovados.
- ASan/UBSan Debug: aprovado.
- 21 pacotes de aliens e dependências da cidade verificados nos assets Android.

O build real NDK/Gradle e o teste em aparelho ainda precisam passar. O relatório completo está no pacote-fonte em `docs/TEST_REPORT.md`.
