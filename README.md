# CoWorking Manager

Sistema de gerenciamento de espaços de coworking feito em Java puro, com
menu interativo no terminal e persistência em arquivos JSON.

## Funcionalidades

- **Espaços**: cadastro e gerenciamento de `Auditório`, `Cabine Individual` e
  `Sala de Reunião`, cada um com capacidade, preço por hora, disponibilidade e
  regras próprias.
- **Reservas**: criação e controle de reservas de espaços, com status.
- **Pagamentos**: registro de pagamentos das reservas, com método de pagamento.
- **Relatórios**: listagens consolidadas de espaços, reservas e pagamentos.

## Conceitos praticados

- Programação orientada a objetos: herança, polimorfismo, encapsulamento.
- Exceções próprias de domínio (`CapacidadeInvalida`, `EspacoInvalido`,
  `ReservaInvalida`, `PagamentoInvalido`, entre outras).
- Separação em camadas: `model`, `dao`, `service`, `view`, `exception`.
- Padrão DAO com persistência em JSON (biblioteca Gson).

## Como rodar

Pré-requisito: JDK 21 e Maven.

```bash
mvn package
java -jar target/CoWorkingManager.jar
```

No menu, digite o número da opção desejada (0 sai). Os arquivos de dados ficam
em `data/` (`espacos.json`, `reservas.json`, `pagamentos.json`) e são lidos
relativos ao diretório onde o comando é executado — rode a partir da raiz do
projeto.

## Estrutura do projeto

```
src/
  model/        entidades de domínio (Espaco e subtipos, Reserva, Pagamento)
  dao/          acesso e persistência em JSON
  service/      regras de negócio
  view/         telas do menu no terminal
  exception/    exceções de domínio
data/           arquivos JSON de dados
```

## Créditos

Wallif Ruan Sales Feitoza.

## Licença

MIT — veja [LICENSE](LICENSE).
