# qa-banking-automation
“Projetos de automação com Cypress, WireMock e APIs, simulando cenários de bancos”.

# QA Banking Automation

Projetos de automação com **Cypress**, **WireMock** e **APIs**, simulando cenários bancários.

## Estrutura inicial
- `cypress/e2e/transferencia_limite.cy.js` → Teste de transferência acima do limite diário.
- `cypress/fixtures/usuario.json` → Dados fictícios de usuário.
- `wiremock/` → Configurações futuras para simular APIs de limite de transferência.
- `docs/` → Documentação dos cenários.

## Cenários planejados
- ✔️ Transferência acima do limite → deve bloquear e exibir mensagem de erro.
- ⏳ Transferência válida → deve concluir com sucesso.
- ⏳ Serviço de limite indisponível → mock com WireMock.
