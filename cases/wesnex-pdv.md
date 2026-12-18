# WESNEX PDV — Estudo de caso técnico

## Contexto

Sistema de gestão criado originalmente para uma operação própria de alimentação, com o nome Point do Frango, e atualmente em evolução como WESNEX PDV. O objetivo é integrar pedidos, cozinha, estoque e caixa, reduzindo tarefas manuais e mantendo os registros operacionais consistentes.

O produto comercial permanece em desenvolvimento. Este estudo de caso apresenta decisões técnicas descritas no projeto; não é uma certificação de segurança, escala ou prontidão comercial.

## Arquitetura

- Aplicação modular em **Java 17 e Spring Boot 3**, com módulos por domínio.
- API REST documentada com OpenAPI, persistência PostgreSQL via Spring Data JPA e migrações Flyway.
- Interface web com HTML, CSS e JavaScript; comunicação em tempo real com a cozinha via Server-Sent Events.
- Autenticação e perfis de acesso com Spring Security e JWT.
- Empacotamento Docker e implantação no Render; automação de qualidade com GitHub Actions.

## Desafio técnico: consistência de estoque sob concorrência

Quando pedidos simultâneos disputam o último item disponível, uma validação isolada no frontend não evita que ambos sejam aceitos. A regra deve ser garantida na transação do backend.

A abordagem documentada utiliza bloqueio pessimista no banco de dados para proteger a leitura e a atualização do estoque. O backend verifica a disponibilidade durante a transação e registra a movimentação de forma consistente.

**Evidência registrada no projeto:** teste automatizado de concorrência com 20 threads. Esse número descreve um cenário de teste, não a capacidade máxima de usuários simultâneos. O resultado não foi reexecutado nesta revisão do portfólio.

## Qualidade e segurança

- Testes com JUnit 5, MockMvc e Spring Boot Test.
- Senhas protegidas com BCrypt; autorização por perfil de acesso.
- Validação dos valores no servidor, proteção contra XXE na importação XML e políticas de segurança no navegador.

## Aprendizados

- Regras críticas precisam ser protegidas no backend, e não apenas na interface.
- Transações, concorrência e testes são essenciais em sistemas que lidam com estoque e valores.
- A arquitetura precisa atender ao problema de negócio, mantendo espaço para evoluir com segurança.

## Próximos passos

Validar novamente os cenários de carga e concorrência, amadurecer o isolamento multiestabelecimento e preparar uma demonstração com dados fictícios e sem informações operacionais privadas.

[Voltar ao perfil](../README.md)
