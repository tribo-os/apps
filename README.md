# Aplicativos do Tribo OS

Cada versão aponta para um commit completo e um pacote em `pacotes/<id>-<sha256>.zip` nesse commit. A identidade permanece estável quando o nome muda. Para atualizar, publique o novo pacote, altere a ficha, assine o arquivo inteiro e atualize a referência no registro.

Verificação com a chave pública previamente conferida do registro

```sh
openssl dgst -sha256 -verify ../registro-tribo/tribo-os.pem -signature aplicativos.sig aplicativos.json
```
