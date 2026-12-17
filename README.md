# demo-parent

POM pai do app de demonstração: `labs.demo:demo-parent`. Herda do `spring-boot-starter-parent` 2.7.18 (ADR-0020) e concentra as versões de todas as dependências de terceiros e dos plugins, mais a publicação no GitHub Packages. Só dados sintéticos ou públicos.

## Estado

Versão 2.0.0 (base Spring Boot 2.7.18; a 1.0.0 era sem Boot). Etapas do plano: P5 (N1). Decisões relacionadas: D-29, D-39, ADR-0005, ADR-0020.

## Onde mora cada versão

- **Gerenciada pelo Boot:** sobrescrita pela property do próprio Boot (`log4j2.version`, `jackson-bom.version`, `spring-framework.version`, `jetty.version` e outras), para a família inteira andar junta. Vale para os alvos do vuln fixer, que ficam na versão medida mesmo quando o Boot traz outra.
- **Fora do Boot:** declarada no `dependencyManagement`, como antes.
- **Novas para o `pay-query-ms`:** `jnats`, `json-schema-validator`, o BOM do Testcontainers (só testes) e o driver do PostgreSQL (`postgresql.version`, igual ao do Boot).
- **Plugins:** os do Boot; aqui só o `cyclonedx-maven-plugin`.

## Contexto

Este repositório faz parte do laboratório open-eda-labs: workflows agênticos disparados por eventos, com Argo Workflows e padrões abertos. Cada peça trocável é um repositório que só depende do contrato versionado em `triage-contract` (D-01, D-27).

A fonte da verdade é o [Plano Mestre](https://github.com/open-eda-labs/open-eda-labs.github.io/blob/main/docs/PLANO_MESTRE.md).

As regras do laboratório valem para todos os repositórios e estão no [perfil da organização](https://github.com/open-eda-labs).

## Regra de ouro (ADR-0005)

A correção de vulnerabilidade nasce aqui ou na [demo-lib](https://github.com/open-eda-labs/demo-lib), nunca no [pay-query-ms](https://github.com/open-eda-labs/pay-query-ms) (antigo `demo-service`). Uma versão nova é publicada no GitHub Packages e o serviço só sobe a versão que consome. Por isso nenhuma versão de terceiro é declarada fora deste POM.

As versões estão vulneráveis de propósito (lista em `pay-query-ms/docs/dependency-proposal.md`): ignore Dependabot e alertas do GitHub e não corrija fora do pipeline do vuln fixer. Das transitivas vulneráveis, okio continua vindo pela árvore (okhttp). json-smart e kotlin-stdlib são gerenciadas pelo Boot em outra versão; `json-smart.version` e `kotlin.version` as devolvem à versão medida (2.5.0 e 1.4.10).

## Construir e publicar

JDK 21 e Maven 3.9:

```sh
mvn -B -ntp install    # instala no ~/.m2 local, para construir a demo-lib e o pay-query-ms
```

O push de uma tag `vX.Y.Z` roda `.github/workflows/release.yml` e publica em `https://maven.pkg.github.com/open-eda-labs/demo-parent` com o `GITHUB_TOKEN` do workflow. Ler o pacote de outro repositório exige liberar o acesso de leitura ao pacote nos repositórios da org.

## Release

- [ ] (1) Merge na `main`.
- [ ] (2) Criar a tag `vX.Y.Z`, igual à versão do POM.
- [ ] (3) Conferir o workflow `release`.
- [ ] (4) Nas configurações do pacote no GitHub, liberar leitura para os repositórios `demo-lib` e `pay-query-ms` (ou tornar o pacote público). Não verificado nesta sessão.
- [ ] (5) Só então a `demo-lib` e o `pay-query-ms` podem consumir a versão pelo GitHub Packages.
