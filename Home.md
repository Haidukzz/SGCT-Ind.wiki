# SGCT-Ind — Wiki

**Sequenciamento e balanceamento de carga das cabines de pintura de motores.**
Decide o que cada cabine pinta em seguida e mostra isso numa TV no chão de fábrica, em tempo real.

![Painel de TV](https://raw.githubusercontent.com/Haidukzz/SGCT-Ind/main/docs/img/demo.gif)

> Todos os dados do projeto são sintéticos. Veja [Segurança de Dados](Seguranca-de-Dados).

## Por onde começar

| Quero… | Página |
|---|---|
| Entender o que o sistema faz e para quem | [Requisitos e user stories](Requisitos) |
| Ver a arquitetura | [Arquitetura (C4)](Arquitetura-C4) · [Arquitetura detalhada](Arquitetura-Detalhada) |
| Saber por que foi feito assim | [Decisões técnicas](Decisoes-Tecnicas) |
| Rodar o projeto | [Deploy](Deploy) |
| Acompanhar o sistema funcionando | [Observabilidade](Observabilidade) |
| Ver o modelo matemático | [Formalização do problema](Formalizacao-do-Problema) |
| Ver os resultados | [Resultados da validação](Resultados-da-Validacao) |
| Planejar testes com usuários | [Avaliação com usuários](Avaliacao-com-Usuarios) |

## Stack

Java 21 · Spring Boot 3.3 · Apache Kafka 3.8 · PostgreSQL 16 + Flyway · WebSocket · Docker · Kubernetes ·
GitHub Actions · SonarCloud · Prometheus + Grafana

Código: [github.com/Haidukzz/SGCT-Ind](https://github.com/Haidukzz/SGCT-Ind)
