# Totem Show Foto: atualizações

Este repositório público só distribui o app dos totens. O código-fonte fica num repositório privado, à parte.

- **`atualizacao.json`:** a versão publicada (`versionCode`, `versionName`, endereço do APK e `sha256`). Os totens leem este arquivo a cada 3 horas.
- **`apk/`:** os APKs publicados.

Não edite à mão. As versões novas saem pelo `scripts/publicar.sh` do repositório do app, que confere a assinatura e gera o SHA-256.

Os totens só instalam um APK com o SHA-256 do JSON e assinado com a mesma chave do app já instalado. Um arquivo alterado ou de outra chave é recusado.
