# Fontes Urbanas BR

Índice aberto e versionado de fontes oficiais de urbanismo no Brasil, organizado por município para pessoas e agentes consultarem a origem da regra antes de qualquer interpretação.

## Cobertura inicial

- Goiânia/GO: Plano Diretor, códigos de obras e parcelamento, OODC, HIS, portal legislativo e camada oficial de mapa.

Os registros guardam metadados e links de origem; este repositório não replica texto normativo nem substitui certidão, análise municipal ou responsabilidade técnica.

## Comece aqui

1. Abra o arquivo do município em `data/`.
2. Localize a fonte pelo tema do seu caso.
3. Abra a publicação oficial antes de usar qualquer parâmetro.
4. Registre a data da consulta e o que ainda precisa de confirmação.

Use este repositório para encontrar a fonte primária, não para pular a checagem do caso concreto.

## Uso

Cada arquivo em `data/` segue o [schema](schema/municipio.schema.json). Um consumidor deve filtrar fontes pelo escopo do caso, abrir a URL oficial e registrar uma nova data de consulta antes de afirmar qualquer parâmetro.

O [Arquiteto Sênior BR](https://github.com/thaynarapeixoto/arquiteto-senior-br) pode usar este índice para localizar a fonte primária; o índice não confirma parâmetro aplicável a um lote específico.

## Contribuir

Leia [CONTRIBUTING.md](CONTRIBUTING.md). Contribuições devem apontar para fonte primária do órgão emissor e preservar a trilha de vigência.

## Decisão de desenho

Armazenamos fontes e sua verificabilidade, não “respostas prontas” de zoneamento, porque a regra aplicável depende do endereço, anexos, alterações e manifestação do município.

## Licença

[MIT](LICENSE)
