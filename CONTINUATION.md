

## Resultado da compilação privada #30 — diagnóstico Turnip — 2026-12-07

**Código-fonte:** `marcuscastrooutlok-web/recomp-codeveronica` · branch `android-rebuild` · commit `67961d83d1907eebcb3d354ce2af5253cfd031e6`.
**Build privado:** `marcuscastrooutlok-web/recvx-private-build` · branch `main`.

- Pedido de build: `.github/build-requests/turnip-cvar-rebuild-20261206.txt`; commit do pedido `56d0cef97c11b35d9ef0ec06bf588fd2380aa216`.
- Workflow [#30](https://github.com/marcuscastrooutlok-web/recvx-private-build/actions/runs/47721307523), run ID `47721307523`: conclusão `success`; job `android-apk` ID `146309357729`, todas as etapas concluídas com sucesso.
- A execução usou exatamente o commit-fonte solicitado `67961d83d1907eebcb3d354ce2af5253cfd031e6` e SDK de diagnóstico ReXGlue `4ef8d03eabd318de2c77d5778de352ce0ccd34f9`.
- A geração privada das fontes, configuração NDK/SDK, compilação das bibliotecas Android ARM64, validação de bibliotecas nativas e upload foram concluídos.
- APK `recvx-private-android-arm64`, artefato ID `16019696315`, tamanho `50,713,486 bytes`, SHA-256 `702eadabedd67467e1065a8646eb4a3c2929bdb30626eef9f0cf43d5a40f0e41`, criado em 2026-12-07 00:55 UTC; expira em 2027-01-06 00:55 UTC. URL: https://github.com/marcuscastrooutlok-web/recvx-private-build/actions/runs/47721307523/artifacts/16019696315
- Diagnóstico `recvx-private-diagnostics`, artefato ID `16018519873`, 88.291 bytes; expira em 2026-12-21 00:55 UTC.
- O diagnóstico foi baixado e inspecionado. `validation.txt` registra `APK native library validation: PASS`. O relatório confirma que o APK não inclui os dados privados do jogo.
- O log de build contém avisos de compilação de `libadrenotools`, mas não erros fatais. A presença/compilação da integração `libadrenotools` não comprova carregamento do driver customizado em execução.
- O relatório de build não contém valores de runtime dos cvars `android_gpu_driver_dir`, `android_gpu_driver_name`, `android_native_lib_dir` e `android_tmp_dir`, nem evidência de `adrenotools_open_libvulkan` carregando o driver. Portanto, a compilação #30 está aprovada tecnicamente, mas a questão do Turnip permanece **não validada em aparelho**.
- Próximo passo: usuário instalar APK #30 e coletar logcat após iniciar o jogo, filtrando `RECVX-CVAR-DIAG`, `RECVX-DRIVER`, `RECVX-VK-DRIVER` e mensagens de Vulkan/adrenotools. Verificar os quatro cvars e se a abertura do loader customizado teve sucesso. Não alterar controles ou código de input nesta etapa.
- A compilação #29 continua sendo a última versão de referência testada pelo usuário; #30 é o novo APK compilado, ainda aguardando teste físico.

**Local deste registro:** `marcuscastrooutlok-web/recomp-codeveronica` · branch `android-rebuild` · `CONTINUATION.md`.
