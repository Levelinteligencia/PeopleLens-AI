# PeopleLens AI

**People Analytics governado, com uma IA que sabe o que não deve responder.**

Um projeto autoral da **LevelInteligencIA** — People Analytics · Engenharia de Dados · Qualidade de Dados · Governança de Dados · IA/MCP.

`351 testes passando` · `35 ADRs` · `18 contratos de KPI` · `87 checagens de qualidade de dados`

---

## O problema

Dado de RH raramente chega pronto. Ele vem de vários sistemas, em formatos diferentes, com nomes divergentes para o mesmo conceito, campos faltando, duplicidades e IDs inconsistentes. Para completar, a empresa muda: a mesma área troca de nome, de estrutura e de dono ao longo dos anos.

O resultado prático, conhecido por quem já liderou People Analytics:

- cada analista calcula turnover de um jeito;
- ninguém sabe dizer de onde veio um número;
- a liderança para de confiar na área.

Colocar um LLM em cima dessa base não resolve. Industrializa o problema — porque agora o número errado chega fluente e com confiança.

## O que é o PeopleLens

O PeopleLens transforma dados de RH heterogêneos e de baixa qualidade em uma **camada analítica governada**, acessível por linguagem natural — com uma diferença central: a IA sabe o que pode responder e, mais importante, o que **não pode**.

## A tese

> **IA não deve definir nem calcular KPIs de pessoas. Quem define e governa é o People Analytics.**

No PeopleLens, a IA lê a pergunta e comunica o resultado. Tudo o que fica entre uma coisa e outra é governado: definição do indicador, cálculo, certificação e controle de acesso têm donos e regras próprias. A IA fica no fim dessa cadeia, nunca no começo.

## Princípios

- **Só KPI certificado vira resposta.** Indicador sem dono, sem regra e sem aprovação não é respondido — é recusado, com explicação do que falta para ele poder ser respondido.
- **Recusa é resultado, não erro.** Quando o período não é suportado, o termo não existe no vocabulário governado ou a evidência não sustenta a resposta, o PeopleLens diz isso claramente e oferece os caminhos válidos. Ele nunca "adivinha" um mapeamento.
- **Privacidade por desenho.** Grupos pequenos são suprimidos para que nenhuma pessoa possa ser identificada a partir de um recorte.
- **Rastreabilidade.** Todo número pode ser seguido de volta até a sua origem: regra de negócio, tabela analítica e sistema fonte.
- **Limitações honestas.** O que ainda não existe está declarado como não existente. Nada aqui finge ser mais do que é.

## Demonstração

O projeto roda sobre dados **100% sintéticos** de uma empresa fictícia, gerados de propósito com os problemas reais descritos acima. Nenhum dado de empresa real é usado.

Exemplos do comportamento esperado:

- *"Qual foi o turnover de Customer Service em 2025?"* → resposta factual, com nível de confiança certificado.
- *"Qual área teve o maior turnover em 2025?"* → ranking governado, com supressão de grupos pequenos aplicada.
- *"Qual foi o turnover de Tecnologia no 2º trimestre de 2026?"* → **recusa inteligente**: o indicador é anual e não existe área chamada "Tecnologia" no vocabulário governado. A resposta oferece as áreas e períodos válidos, sem inventar equivalências.

## Status

Arquitetura e fluxo central do agente implementados e validados. Interface de usuário ainda não implementada. Projetado para operar em **PT-BR e EN-US**, com a mesma pergunta produzindo a mesma interpretação nos dois idiomas.

## Sobre a LevelInteligencIA

A LevelInteligencIA é uma consultoria de IA aplicada a dados fundada por Samantha Fernandes, engenheira de dados e IA com mais de 13 anos de experiência em People Analytics, analytics e automação. Transformamos dados em direção.

- LinkedIn: https://www.linkedin.com/company/levelinteligencia

---

© 2026 LevelInteligencIA. Todos os direitos reservados. Este repositório é publicado para fins de demonstração e portfólio; o código e a documentação não podem ser copiados, modificados ou redistribuídos sem autorização prévia.
