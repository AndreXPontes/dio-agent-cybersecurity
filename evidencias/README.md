# Evidências dos testes — DIO Agent Cybersecurity

As capturas abaixo documentam os testes realizados com o Hermes no VS Code.

1. `01-analise-sql-injection.png` — análise inicial do código vulnerável e identificação de SQL Injection.
2. `02-servidor-ubuntu-pergunta-inicial.png` — início do cenário de avaliação de um servidor Ubuntu exposto à internet.
3. `03-contexto-do-servidor.png` — coleta de informações sobre finalidade e aplicação hospedada.
4. `04-servicos-expostos-e-flask.png` — perguntas sobre serviços expostos e configuração do Flask.
5. `05-pergunta-sobre-acesso-e-ambiente.png` — o agente solicita contexto de acesso antes de recomendar comandos.
6. `06-validacao-correcao-sql-injection.png` — reanálise confirma a correção com consulta parametrizada e aponta riscos adicionais.

Os testes foram conduzidos sem executar alterações no servidor Ubuntu. A última captura mostra a verificação do código após a correção.
