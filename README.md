# BEN 10: GALVAN — Mobile XLR8

**Versão:** v0.0.8 — XLR8 supersônico  
**Plataforma:** Android NativeActivity / C++20 / OpenGL ES 3.0  
**ABI:** arm64-v8a · **NDK fixado:** 27.2.12479018

Este é o repositório novo e separado. Não substitui nem altera versões antigas.

## v0.0.8 — foco em XLR8

- Aceleração progressiva, velocidade de cruzeiro e turbo.
- Inércia, frenagem ao contraesterçar e direção mais estável em alta velocidade.
- Corrida assistida na parede ao saltar próximo a uma fachada lateral.
- **A:** Arrancada Supersônica.
- **U:** Ciclone Kinecelerano.
- **K:** combo de três golpes rápidos.
- Velocímetro, efeitos residuais, HUD de turbo/obstáculo/escalada e câmera adaptativa.

O controlador é exclusivo do XLR8; as outras formas mantêm o movimento e os poderes que já tinham. Corrida sobre água, câmera lenta, eletricidade estática e garras ainda não estão implementadas. O wall-run usa AABBs e precisa de inspeção visual no aparelho.

## Pacote de build

Anexe à release `v0.0.8` o arquivo:

`BEN10_GALVAN_v008_ANDROID_BUILD.zip`

Este é o pacote mínimo para Android: contém CMake, headers, fontes nativas e todos os assets embarcados em `android/app/src/main/assets`. O ZIP completo do projeto, com os assets-fonte e ferramentas de desenvolvimento, é disponibilizado separadamente na conversa.

SHA-256 do pacote Android:
`88b4f03aa6b0e6fc1587fb7258911137b9fd93ecfb9ff0068c8ab04ac1ce9b9c`

## Gerar APK

Depois que o pacote acima estiver nos assets da release, abra **Actions → Build GALVAN Android APK → Run workflow** e mantenha a tag `v0.0.8`.

O workflow valida o ZIP, instala JDK/SDK/NDK/CMake, compila `arm64-v8a`, verifica assinatura e biblioteca nativa, publica o APK e o checksum na mesma release e guarda cópia como artefato do Actions.

**Não existe APK pronto até o workflow terminar em sucesso e o arquivo `galvan-v0.0.8-debug-arm64.apk` aparecer nos assets da release.**

## Testes do núcleo já realizados

- C++20 Release: aprovado.
- CTest: 1/1 agregado; 16 grupos aprovados.
- ASan/UBSan Debug: aprovado.
- 21 pacotes alienígenas e dependências da cidade verificados nos assets Android.

O build real NDK/Gradle e o teste em aparelho ainda precisam passar. Veja `docs/TEST_REPORT.md` no pacote Android.
