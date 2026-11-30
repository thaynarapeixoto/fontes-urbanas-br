# Como contribuir

1. Crie ou atualize apenas `data/<municipio>-<uf>.json`.
2. Use a fonte primária do ente emissor: diário oficial, sistema legislativo, secretaria competente ou serviço geoespacial oficial.
3. Preencha todos os campos exigidos pelo schema e use a data real da checagem em `last_checked`.
4. Não transcreva parâmetros sem artigo, anexo, folha ou camada de origem.
5. Quando a vigência estiver incerta, use `status: "a_confirmar"` e descreva a pendência em `notes`.

Não inclua documentos de clientes, pareceres, dados pessoais, PDFs sem origem pública ou conteúdo protegido por acesso restrito.
