🧪 Fundamentos do Teste de Software

Aula 1 — Tipos e Níveis da Pirâmide de QA

👩‍💻 Aluno: Sofia
🎓 Turma: 2IG-DS
📅 Data: 14/08/2026
📚 Curso: Desenvolvimento de Sistemas — SENAI

📌 Sobre a atividade

Esta atividade apresenta os fundamentos do teste de software, abordando a importância da qualidade durante o desenvolvimento de sistemas.

A prática foi realizada a partir de um estudo de caso da empresa fictícia TechSolutions, responsável por um aplicativo de gestão de eventos acadêmicos.

🎯 Objetivos
Compreender a importância dos testes de software;
Diferenciar erro, defeito (bug) e falha;
Identificar testes funcionais e não funcionais;
Conhecer os níveis de teste;
Analisar código e identificar possíveis defeitos;
Validar regras de negócio por meio de testes.
🧠 Conteúdos estudados
🐞 Erro, Bug e Falha

Foi estudada a relação entre os três conceitos:

Erro → Defeito/Bug → Falha

Erro: engano cometido durante o desenvolvimento;
Defeito/Bug: problema presente no código;
Falha: comportamento incorreto percebido durante a execução.
⚙️ Tipos de Teste
Tipo	Objetivo
🟢 Funcional	Verificar o que o sistema faz
🔵 Não Funcional	Avaliar como o sistema funciona

Exemplos estudados incluem aplicação de cupons, funcionamento de botões, desempenho, segurança e capacidade de acesso simultâneo.

🏗️ Níveis de Teste

A atividade apresentou os principais níveis da Pirâmide de Testes:

Unitário — testa funções ou métodos isoladamente;
Integração — verifica a comunicação entre módulos;
Sistema — testa a aplicação completa;
Aceitação (UAT) — valida se o sistema atende às necessidades do usuário.
💻 Estudo de Caso — TechSolutions

O sistema analisado é um aplicativo de gestão de eventos acadêmicos, envolvendo:

📝 Inscrição em eventos;
👤 Validação da idade do aluno;
🎟️ Controle de vagas;
💰 Aplicação de cupons de desconto;
✅ Realização do checkout;
📊 Controle das vagas restantes.

A análise foi realizada sobre um código desenvolvido em Python.

🐛 Bug encontrado

Durante o teste da função calcular_valor_ingresso(), foi identificado um problema no cupom ALUNO10.

O código utilizava:

valor_final = valor_base - 10

Isso funciona para um ingresso de R$ 100,00 apenas por coincidência, pois R$ 10 corresponde exatamente a 10% desse valor.

O correto seria calcular 10% do valor do ingresso, utilizando:

valor_final = valor_base * 0.90

Assim, o desconto funciona corretamente para diferentes valores.

🔎 Classificação dos testes
Teste do cupom

Tipo: Teste Funcional ✅

O teste verifica se uma funcionalidade prevista pelo sistema — aplicar 10% de desconto — está funcionando corretamente.

Teste da função validar_inscricao()

Nível: Teste Unitário 🧩

A função é analisada isoladamente, sem depender das demais funções do sistema.

🛠️ Tecnologias utilizadas
🐍 Python
💻 Visual Studio Code
🔍 Teste de Mesa
🧪 Testes de Software / QA
📂 Estrutura do repositório
📦 aula1-teste-software
 ┣ 📄 README.md
 ┗ 📄 codigo.py
🚀 Aprendizado

A atividade permitiu compreender que os testes são fundamentais para identificar defeitos antes que eles causem falhas para os usuários, contribuindo para a qualidade, confiabilidade e funcionamento correto de um sistema.

👩‍💻 Desenvolvido por Sofia

Curso de Desenvolvimento de Sistemas — SENAI

🧪 Testar não é apenas encontrar erros. É garantir qualidade.
