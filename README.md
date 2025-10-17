# 🔧 Sistema de Gestão de Oficina Mecânica - Modelo Conceitual

[  
[  
[

> **Modelo Entidade-Relacionamento (MER) para sistema de controle e gerenciamento de ordens de serviço em oficina mecânica.**

---

## 📋 Índice

- [Sobre o Projeto](https://www.perplexity.ai/search/analise-o-arquivo-acima-que-e-hTH.UnwES0GdUupMC7KR.g?2=d&5=d&6=a&7=d#-sobre-o-projeto)

- [Descrição do Desafio](https://www.perplexity.ai/search/analise-o-arquivo-acima-que-e-hTH.UnwES0GdUupMC7KR.g?2=d&5=d&6=a&7=d#-descri%C3%A7%C3%A3o-do-desafio)

- [Narrativa do Domínio](https://www.perplexity.ai/search/analise-o-arquivo-acima-que-e-hTH.UnwES0GdUupMC7KR.g?2=d&5=d&6=a&7=d#-narrativa-do-dom%C3%ADnio)

- [Diagrama Conceitual](https://www.perplexity.ai/search/analise-o-arquivo-acima-que-e-hTH.UnwES0GdUupMC7KR.g?2=d&5=d&6=a&7=d#-diagrama-conceitual)

- [Entidades](https://www.perplexity.ai/search/analise-o-arquivo-acima-que-e-hTH.UnwES0GdUupMC7KR.g?2=d&5=d&6=a&7=d#-entidades)

- [Relacionamentos](https://www.perplexity.ai/search/analise-o-arquivo-acima-que-e-hTH.UnwES0GdUupMC7KR.g?2=d&5=d&6=a&7=d#-relacionamentos)

- [Regras de Negócio](https://www.perplexity.ai/search/analise-o-arquivo-acima-que-e-hTH.UnwES0GdUupMC7KR.g?2=d&5=d&6=a&7=d#-regras-de-neg%C3%B3cio)

- [Tecnologias Utilizadas](https://www.perplexity.ai/search/analise-o-arquivo-acima-que-e-hTH.UnwES0GdUupMC7KR.g?2=d&5=d&6=a&7=d#%EF%B8%8F-tecnologias-utilizadas)

- [Como Utilizar](https://www.perplexity.ai/search/analise-o-arquivo-acima-que-e-hTH.UnwES0GdUupMC7KR.g?2=d&5=d&6=a&7=d#-como-utilizar)

- [Estrutura de Arquivos](https://www.perplexity.ai/search/analise-o-arquivo-acima-que-e-hTH.UnwES0GdUupMC7KR.g?2=d&5=d&6=a&7=d#-estrutura-de-arquivos)

- [Próximos Passos](https://www.perplexity.ai/search/analise-o-arquivo-acima-que-e-hTH.UnwES0GdUupMC7KR.g?2=d&5=d&6=a&7=d#-pr%C3%B3ximos-passos)

- [Autor](https://www.perplexity.ai/search/analise-o-arquivo-acima-que-e-hTH.UnwES0GdUupMC7KR.g?2=d&5=d&6=a&7=d#-autor)

---

## 🎯 Sobre o Projeto

Este projeto apresenta um **modelo conceitual completo** para um sistema de gerenciamento de oficina mecânica, desenvolvido utilizando a notação de Peter Chen (Modelo Entidade-Relacionamento).

O diagrama foi elaborado para representar de forma clara e precisa as entidades, relacionamentos e regras de negócio necessárias para controle de ordens de serviço, equipes de mecânicos, serviços executados e peças utilizadas.

## ✨ Principais Características

- ✅ **7 entidades principais** com relacionamentos bem definidos

- ✅ **3 tabelas associativas** para resolução de relacionamentos N:M

- ✅ **Controle completo** de ordens de serviço (OS)

- ✅ **Gestão de equipes** de mecânicos com especialidades

- ✅ **Rastreabilidade** de serviços e peças por OS

- ✅ **Formato XML** editável no Diagrams.net

---

## 📌 Descrição do Desafio

O desafio consiste em criar um **esquema conceitual de banco de dados** para o sistema de controle e gerenciamento de ordens de serviço em uma oficina mecânica, a partir de uma narrativa fornecida.

## 🎯 Objetivos

✅ Identificar entidades, atributos e relacionamentos do domínio

✅ Representar o fluxo completo de atendimento na oficina

✅ Garantir rastreabilidade de serviços, peças e valores

✅ Permitir controle de equipes e especialidades de mecânicos

✅ Modelar o cálculo automático de valores de OS

---

## 📖 Narrativa do Domínio

A narrativa que fundamenta este modelo conceitual é a seguinte:

- Clientes levam **veículos** à oficina para conserto ou revisão periódica

- Cada veículo é designado a uma **equipe de mecânicos** que identifica os serviços necessários

- A equipe preenche uma **Ordem de Serviço (OS)** com data de entrega prevista

- O **valor de cada serviço** é calculado consultando uma tabela de referência de mão de obra

- O **valor das peças** também compõe a OS

- O cliente **autoriza** a execução dos serviços

- A **mesma equipe** avalia e executa os serviços

- Mecânicos possuem **código, nome, endereço e especialidade**

- Cada OS possui **número, data de emissão, valor total, status e data de conclusão prevista**

---

## 🗂️ Diagrama Conceitual

## 🔍 Visão Geral do Modelo

O modelo conceitual foi desenvolvido seguindo as melhores práticas de modelagem de dados, utilizando:

- 🔲 **Retângulos** → Representam entidades

- 🔶 **Losangos** → Representam relacionamentos

- 🔢 **Cardinalidades** → Definem regras de quantidade (1:1, 1:N, N:M)

- 🎨 **Tabelas associativas** → Resolvem relacionamentos N:M

---

## 📦 Entidades

O modelo é composto por **7 entidades principais** e **3 tabelas associativas**:

## 1️⃣ Cliente

Representa os proprietários dos veículos que utilizam os serviços da oficina.

**🔑 Atributos:**

- `id_cliente` (PK)

- `nome`

- `cpf_cnpj`

- `endereco`

- `telefone`

## 2️⃣ Veículo

Automóveis que são levados à oficina para manutenção.

**🔑 Atributos:**

- `id_veiculo` (PK)

- `placa`

- `modelo`

- `ano`

- `id_cliente` (FK)

## 3️⃣ Ordem de Serviço (OS)

Núcleo do sistema, registra todos os serviços executados e peças utilizadas.

**🔑 Atributos:**

- `id_os` (PK)

- `data_emissao`

- `data_conclusao_prevista`

- `valor_total`

- `status` (aguardando, em_execução, concluído, entregue)

- `id_cliente` (FK)

- `id_veiculo` (FK)

- `id_equipe` (FK)

## 4️⃣ Mecânico

Profissionais que executam os serviços na oficina.

**🔑 Atributos:**

- `id_mecanico` (PK)

- `nome`

- `endereco`

- `especialidade` (motor, suspensão, elétrica, funilaria, etc.)

## 5️⃣ Equipe

Agrupamento de mecânicos para execução das ordens de serviço.

**🔑 Atributos:**

- `id_equipe` (PK)

- `nome_equipe`

## 6️⃣ Serviço

Catálogo de serviços oferecidos pela oficina com valores de mão de obra.

**🔑 Atributos:**

- `id_servico` (PK)

- `descricao`

- `valor_mao_obra`

## 7️⃣ Peça

Inventário de peças disponíveis para reposição.

**🔑 Atributos:**

- `id_peca` (PK)

- `descricao`

- `valor_unitario`

---

## 🔄 Tabelas Associativas

Para resolução dos relacionamentos **muitos-para-muitos** (N:M), foram criadas tabelas associativas:

## 🔹 Equipe_Mecanico

Relaciona mecânicos às equipes (um mecânico pode participar de várias equipes).

**🔑 Atributos:**

- `id_equipe` (FK, PK composta)

- `id_mecanico` (FK, PK composta)

## 🔹 OS_Servico

Registra quais serviços foram executados em cada OS.

**🔑 Atributos:**

- `id_os` (FK, PK composta)

- `id_servico` (FK, PK composta)

- `quantidade`

- `valor_total_servico`

## 🔹 OS_Peca

Registra quais peças foram utilizadas em cada OS.

**🔑 Atributos:**

- `id_os` (FK, PK composta)

- `id_peca` (FK, PK composta)

- `quantidade`

- `valor_total_peca`

---

## 🔗 Relacionamentos

O modelo estabelece os seguintes relacionamentos com cardinalidades bem definidas:

| 🔄 Relacionamento | 📤 Origem | 📥 Destino | 🔢 Cardinalidade | 📝 Descrição                                       |
| ----------------- | --------- | ---------- | ---------------- | -------------------------------------------------- |
| **Possui**        | Cliente   | Veículo    | (1) → (N)        | Um cliente pode possuir vários veículos            |
| **Solicita**      | Cliente   | OS         | (1) → (N)        | Um cliente pode solicitar várias OS                |
| **Referente a**   | Veículo   | OS         | (1) → (N)        | Um veículo pode ter várias OS                      |
| **Executa**       | Equipe    | OS         | (1) → (N)        | Uma equipe executa várias OS                       |
| **Composta por**  | Equipe    | Mecânico   | (N) → (M)        | Equipes têm vários mecânicos (via Equipe_Mecanico) |
| **Contém**        | OS        | Serviço    | (N) → (M)        | Uma OS contém vários serviços (via OS_Servico)     |
| **Utiliza**       | OS        | Peça       | (N) → (M)        | Uma OS utiliza várias peças (via OS_Peca)          |

---

## 📋 Regras de Negócio

O modelo implementa as seguintes regras de negócio:

## 🔹 Gestão de Clientes e Veículos

- Um cliente pode possuir múltiplos veículos

- Cada veículo pertence a apenas um cliente

- Clientes podem ser pessoa física (CPF) ou jurídica (CNPJ)

## 🔹 Ordens de Serviço

- Cada OS está vinculada a um único cliente e veículo

- Uma OS é designada a uma equipe específica

- O valor total da OS é calculado somando serviços e peças

- A OS possui status rastreável (aguardando → em execução → concluído → entregue)

## 🔹 Equipes e Mecânicos

- Mecânicos podem participar de múltiplas equipes

- Cada mecânico possui uma especialidade registrada

- Equipes são responsáveis por avaliar e executar serviços

## 🔹 Serviços e Peças

- Valores de mão de obra são consultados na tabela de serviços

- Valores de peças são calculados: quantidade × valor unitário

- Rastreabilidade completa de serviços e peças por OS

---

## 🛠️ Tecnologias Utilizadas

- **[Diagrams.net](https://app.diagrams.net/)** → Ferramenta de modelagem de diagramas

- **Notação Peter Chen** → Modelo Entidade-Relacionamento clássico

- **Formato XML** → Garantia de portabilidade e editabilidade

- **GitHub** → Controle de versão e documentação

---

## 🚀 Como Utilizar

## 📋 Pré-requisitos

- Navegador web (para acesso ao app.diagrams.net)

- GitHub Desktop (opcional, para versionamento local)

## 🔽 Abrindo o Diagrama

1. Acesse **[app.diagrams.net](https://app.diagrams.net/)**

2. Clique em **"Abrir arquivo existente"**

3. Selecione o arquivo `der_oficina.xml`

4. O diagrama será carregado e estará pronto para edição

## 📤 Exportando o Diagrama

**Para PNG/JPG:**

text

`File → Export as → PNG/JPEG`

**Para PDF:**

text

`File → Export as → PDF`

**Para SQL (próxima etapa):**

text

`O modelo conceitual pode ser convertido em modelo lógico e posteriormente em scripts SQL DDL.`

---

## 📁 Estrutura de Arquivos

text

`📦 oficina-mecanica-modelo-conceitual  ┣ 📂 assets ┃ ┗ 📜 der_oficina.png ┣ 📜 der_oficina.xml ┣ 📜 LICENSE ┗ 📜 README.md`

---

## 🎯 Próximos Passos

-  Converter modelo conceitual em modelo lógico

-  Adicionar atributos detalhados (tipos de dados, constraints)

-  Normalização até 3FN (Terceira Forma Normal)

-  Criação de scripts SQL DDL

-  Implementação de stored procedures para cálculo de valores

-  Desenvolvimento de triggers para atualização de status

-  Criação de views para consultas frequentes

-  Implementação de sistema de histórico de preços

---

## 📌 Observações Técnicas

## 🔹 Resolução de Relacionamentos N:M

Os relacionamentos **muitos-para-muitos** foram adequadamente resolvidos através de tabelas associativas:

- Equipe ↔ Mecânico (via Equipe_Mecanico)

- OS ↔ Serviço (via OS_Servico)

- OS ↔ Peça (via OS_Peca)

## 🔹 Rastreabilidade

O modelo permite rastreamento completo de:

- Quais serviços foram executados em cada OS

- Quais peças foram utilizadas e em que quantidade

- Quais mecânicos compõem cada equipe

- Histórico de OS por cliente e por veículo

## 🔹 Extensibilidade

Caso novas regras de negócio sejam adicionadas, o modelo pode ser facilmente expandido:

- Histórico de preços de peças e serviços

- Especialização de equipes por tipo de serviço

- Sistema de agendamento de OS

- Controle de estoque de peças

- Avaliação de satisfação do cliente

---

## 👨‍💻 Autor

**Desenvolvido por:** Hormy Soares Filho (Kiko)  
**GitHub:** [@KikoSoares-DataDriven](https://github.com/KikoSoares-DataDriven)  
**Especialização:** Automações, IA e Nocode, Power BI  
**Localização:** Rio Grande do Sul, Brasil

---

## 📝 Licença

Este projeto está sob a licença MIT. Veja o arquivo `LICENSE` para mais detalhes.

---

## 📚 Referências

- [Notação de Peter Chen - Modelo ER](https://en.wikipedia.org/wiki/Entity%E2%80%93relationship_model)

- [Normalização de Banco de Dados](https://www.devmedia.com.br/normalizacao-de-dados-teoria-e-pratica/29665)

- [Documentação Diagrams.net](https://www.diagrams.net/doc/)

- [Modelagem de Dados para Sistemas de Gestão](https://www.astera.com/pt/type/blog/data-modeling-best-practices/)

---

<div align="center">

## ⭐ Se este projeto foi útil, considere dar uma estrela no repositório!

**Feito com 💙 e ☕ por [KikoSoares-DataDriven](https://github.com/KikoSoares-DataDriven)**

</div>
