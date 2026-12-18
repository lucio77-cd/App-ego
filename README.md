# App-ego

**Autoconhecimento e prevenção de recaídas por meio da identificação de padrões pessoais.**

O App-ego é uma proposta de aplicativo para apoiar pessoas que desejam mudar ou superar um comportamento aditivo. A ideia central é transformar registros voluntários do cotidiano — episódios de consumo, vontade de consumir, situações difíceis e estratégias que ajudaram — em conhecimento sobre padrões individuais e planos práticos de prevenção.

> **Princípio do produto:** cada registro gera informação; a informação ajuda a reconhecer situações de risco; o reconhecimento permite preparar uma resposta antes que o comportamento aconteça.

O App-ego está em fase de concepção e documentação. Este README registra a hipótese de trabalho, a fundamentação científica inicial, o fluxo funcional e os princípios que deverão orientar o desenvolvimento. As funcionalidades descritas são propostas, não recursos já implementados.

---

## 1. Problema e hipótese do projeto

Uma pessoa pode apresentar maior vontade de consumir ou repetir um comportamento em determinadas circunstâncias: locais, horários, estados emocionais, pessoas, atividades ou acontecimentos que tenham sido associados anteriormente ao comportamento.

A hipótese que orienta o App-ego é:

**Ao registrar tanto episódios de queda quanto situações de vontade ou resistência, o usuário poderá reconhecer fatores que se repetem antes do comportamento e desenvolver estratégias personalizadas para enfrentar situações semelhantes no futuro.**

O aplicativo não deve presumir que uma coincidência seja a causa de uma recaída. Ele deve identificar recorrências, apresentar hipóteses com transparência e permitir que o próprio usuário avalie se fazem sentido.

### O que o aplicativo pretende fazer

1. Ajudar o usuário a definir uma meta pessoal.
2. Facilitar o registro de episódios de consumo ou de repetição do comportamento.
3. Registrar vontades, situações de risco e ocasiões em que o usuário conseguiu resistir.
4. Organizar os antecedentes relatados: horário, local, contexto, emoções e acontecimentos.
5. Identificar padrões individuais sem afirmar causalidade indevida.
6. Criar planos de enfrentamento e lembretes preventivos, com autorização do usuário.
7. Avaliar quais estratégias foram úteis e aprender com novos registros.

---

## 2. Fundamentação científica inicial

A pesquisa inicial concentra-se em aprendizagem associativa, estímulos condicionados, craving (fissura ou desejo intenso), motivação e recaída. A literatura consultada oferece suporte especialmente para a relação entre pistas associadas ao uso de substâncias, craving e resultados posteriores de consumo ou recaída.

### Artigos de referência

#### 2.1 Association of Drug Cues and Craving With Drug Use and Relapse: A Systematic Review and Meta-analysis

**Autores:** Nilofar Vafaie e Hedy Kober  
**Publicação:** *JAMA Psychiatry*, 2022, 79(7), 641–650.  
**DOI:** [10.1001/jamapsychiatry.2022.1240](https://doi.org/10.1001/jamapsychiatry.2022.1240)  
**Acesso:** [JAMA Network](https://jamanetwork.com/journals/jamapsychiatry/fullarticle/2793124) · [PubMed](https://pubmed.ncbi.nlm.nih.gov/35648415/)

**Resumo em uma frase:** A metanálise de 237 estudos e 51.788 participantes encontrou associação prospectiva entre indicadores de pistas relacionadas a drogas ou craving e consumo ou recaída posteriores.

**Contribuição para o App-ego:** sustenta a relevância de acompanhar pistas e desejo ao longo do tempo, em vez de registrar somente o episódio de consumo.

**Cuidado de interpretação:** os resultados são associações prospectivas e não significam que toda pista cause uma recaída ou que o efeito seja igual para todas as pessoas.

#### 2.2 The Incentive-Sensitization Theory of Addiction 30 Years On

**Autores:** Terry E. Robinson e Kent C. Berridge  
**Publicação:** *Annual Review of Psychology*, 2025, 76, 29–58.  
**DOI:** [10.1146/annurev-psych-011624-024031](https://doi.org/10.1146/annurev-psych-011624-024031)  
**Acesso:** [Annual Reviews](https://www.annualreviews.org/content/journals/10.1146/annurev-psych-011624-024031) · [PubMed](https://pubmed.ncbi.nlm.nih.gov/39094061/) · [Texto completo no PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11773642/)

**Resumo em uma frase:** A teoria da sensibilização por incentivo propõe que sistemas cerebrais ligados à motivação podem intensificar o “querer” associado a pistas de recompensa sem necessariamente aumentar o prazer (“gostar”) produzido pelo consumo.

**Contribuição para o App-ego:** ajuda a explicar por que uma situação associada ao comportamento pode despertar desejo intenso e por que desejo e prazer não devem ser tratados como a mesma coisa.

**Cuidado de interpretação:** é uma teoria explicativa sobre mecanismos de adição; não permite diagnosticar uma pessoa nem prever individualmente quando ocorrerá uma recaída.

### Síntese da pesquisa

Os trabalhos apoiam a investigação de pistas, desejo e contexto como elementos relevantes para compreender o consumo e a recaída. Eles não demonstram, por si só, que um gatilho seja responsável pelo primeiro contato com uma substância, nem autorizam generalizar automaticamente os resultados de transtornos por uso de substâncias para todo comportamento compulsivo.

A pesquisa deverá continuar, incluindo estudos sobre avaliação ecológica momentânea (EMA), autorregistro, prevenção de recaídas, intervenções digitais e dependências comportamentais. Cada referência adicionada deverá ser conferida quanto a autores, título, periódico, ano, DOI e população estudada.

---

## 3. Conceitos usados no produto

- **Episódio de queda:** ocorrência do comportamento que o usuário pretende mudar ou evitar. O termo é descritivo e não deve ser usado para culpabilizar.
- **Vontade / craving:** desejo ou impulso relatado pelo usuário, com intensidade que pode variar.
- **Antecedente:** acontecimento, situação ou condição relatada antes de uma vontade ou episódio.
- **Pista ou possível gatilho:** fator que aparece repetidamente associado à vontade ou ao comportamento. É uma hipótese a investigar, não uma causa presumida.
- **Estratégia de enfrentamento:** ação que o usuário escolhe para atravessar uma situação de risco.
- **Padrão pessoal:** recorrência observada nos registros de uma pessoa, acompanhada de contexto, frequência e incerteza.

O produto deve distinguir claramente:
1. o que o usuário relatou;
2. o que os dados mostram como recorrência;
3. o que o sistema sugere como hipótese;
4. o que o usuário reconhece como relevante.

---

## 4. Fluxo principal do aplicativo

### Etapa 1 — Primeiro acesso e definição da meta

O usuário informa:
- qual comportamento ou uso deseja acompanhar;
- qual é sua meta;
- há quanto tempo percebe a dificuldade, se desejar informar;
- quais formas de acompanhamento aceita;
- se deseja notificações preventivas e em quais horários.

A meta deve ser configurável. O aplicativo não deve impor abstinência como única opção: dependendo do caso, a estratégia apropriada pode envolver redução de danos e acompanhamento profissional.

### Etapa 2 — Tela inicial e acompanhamento diário

A tela inicial apresenta:
- meta atual;
- progresso desde o último episódio registrado, quando aplicável;
- atalhos para registrar uma queda ou uma vontade;
- resumo de padrões já identificados;
- plano de prevenção ativo.

O contador de dias é apenas uma informação complementar. Uma queda não apaga aprendizados, estratégias praticadas ou progresso anterior.

### Etapa 3 — Registro de queda

O registro deve ser simples, acolhedor e sem julgamento.

**Informações propostas:**
- data e horário, preenchidos automaticamente e editáveis;
- local ou tipo de ambiente, com opção de não informar;
- companhia: sozinho, acompanhado ou preferência por não responder;
- atividade que estava realizando;
- acontecimentos anteriores;
- emoções percebidas;
- estímulos ou situações que chamaram sua atenção;
- campo de texto livre;
- observações opcionais sobre o episódio.

O usuário pode registrar que não sabe o que aconteceu antes. Não se deve obrigá-lo a escolher um gatilho.

### Etapa 4 — Registro de vontade sem consumo

Este registro é tão importante quanto o registro de queda.

**Informações propostas:**
- data e horário;
- local e contexto;
- intensidade da vontade;
- emoção ou acontecimento antecedente;
- estratégia utilizada;
- resultado: a vontade diminuiu, permaneceu, aumentou ou houve consumo posteriormente.

Esses registros ajudam a encontrar fatores associados tanto ao risco quanto à resistência.

### Etapa 5 — Análise de padrões

O sistema organiza os registros e procura recorrências em dimensões como:
- horário e período do dia;
- dia da semana;
- local ou tipo de ambiente;
- emoções;
- atividades;
- companhia e contexto social;
- acontecimentos anteriores;
- intensidade da vontade;
- estratégias utilizadas e resultados.

A análise deve considerar também a frequência com que cada contexto aparece sem uma queda. Por exemplo, estar em casa muitas vezes não significa que casa seja um gatilho se a pessoa também permanece em casa frequentemente sem sentir vontade ou consumir.

### Etapa 6 — Apresentação de hipóteses ao usuário

O aplicativo apresenta descobertas de forma gradual:

- **Sinal inicial:** há poucos registros ou uma recorrência ainda incerta.
- **Padrão recorrente:** determinado fator ou combinação aparece repetidamente.
- **Padrão reconhecido:** o usuário avalia e confirma que aquele contexto representa uma situação de risco para ele.

Não haverá um número universal de episódios que automaticamente confirme um gatilho. A confiança deve considerar quantidade e qualidade dos registros, repetição, contexto, dados de comparação e incerteza.

### Etapa 7 — Plano personalizado de prevenção

Quando um padrão relevante for identificado, o aplicativo poderá sugerir que o usuário monte um plano:

1. reconhecer os sinais de que a situação está começando;
2. escolher uma ação preventiva;
3. identificar uma pessoa de confiança, se desejar;
4. planejar como sair ou modificar o contexto;
5. escolher uma atividade alternativa;
6. definir o que fazer se a vontade aumentar;
7. indicar quando procurar ajuda profissional ou apoio de emergência.

As estratégias devem ser revisadas pelo usuário. O sistema não deve apresentar recomendações genéricas como tratamento individualizado.

### Etapa 8 — Notificação preventiva e acompanhamento

Com autorização, o aplicativo pode enviar uma notificação antes de um período ou situação que os registros indiquem como potencialmente difícil.

Exemplo ilustrativo:

> **Um momento que merece atenção está se aproximando.**  
> Seus registros mostram que algumas situações difíceis ocorreram à noite, quando você estava sozinho em casa. Que tal revisar seu plano de prevenção?

Após o período, o aplicativo pode perguntar:
- Você passou por essa situação?
- Sentiu vontade?
- Utilizou alguma estratégia?
- O que ajudou?
- O que poderia ser diferente na próxima vez?

O alerta deve ser discreto, configurável e protegido contra exposição involuntária do usuário. Não deve afirmar que uma recaída é certa ou iminente.

---

## 5. Mapa inicial de telas

A navegação proposta tem cinco áreas principais:

| Área | Responsabilidade |
|---|---|
| **Início** | Meta, progresso e atalhos de registro |
| **Registros** | Histórico de quedas, vontades e situações de resistência |
| **Meus padrões** | Gráficos, recorrências e hipóteses de gatilhos |
| **Prevenção** | Planos de enfrentamento, estratégias e notificações |
| **Configurações** | Meta, privacidade, segurança e preferências |

### Gráficos e indicadores previstos

- episódios por horário;
- episódios por dia da semana;
- distribuição por local;
- emoções relatadas;
- antecedentes mais recorrentes;
- vontade com e sem consumo;
- estratégias utilizadas e resultados;
- evolução temporal dos padrões.

Gráficos devem exibir quantidade de registros e período analisado. Amostras pequenas precisam ser identificadas como insuficientes para conclusões firmes.

---

## 6. Modelo conceitual de dados

A estrutura abaixo é uma proposta lógica, ainda não vinculada a uma tecnologia ou banco de dados específico.

| Entidade | Conteúdo principal |
|---|---|
| **Usuário** | Identificação, preferências e configurações |
| **Meta** | Comportamento acompanhado, objetivo e estado |
| **Registro** | Tipo de evento, data, horário e contexto |
| **Antecedente** | Situação, atividade, emoção, ambiente e texto livre |
| **Vontade** | Intensidade, duração opcional e evolução |
| **Estratégia** | Ação escolhida e resultado relatado |
| **Padrão** | Fatores recorrentes, evidências e nível de confiança |
| **Plano de prevenção** | Sinais, ações, contatos e alternativas |
| **Notificação** | Regra, horário, autorização e histórico de envio |

### Regras importantes para os dados

- Cada usuário acessa somente os próprios dados.
- Registros originais devem ser preservados; análises podem ser recalculadas.
- Deve ser possível corrigir ou excluir registros.
- Datas devem ser armazenadas de forma consistente, preservando o fuso horário relevante.
- Dados ausentes não devem ser tratados como respostas negativas.
- Localização precisa ser opcional; categorias de ambiente podem ser suficientes.
- Informações sensíveis não devem ser compartilhadas com terceiros para publicidade ou finalidades incompatíveis.
- Exportação e exclusão dos dados devem fazer parte do planejamento do produto.

---

## 7. Princípios de experiência e segurança

### Acolhimento, não punição

O aplicativo não deve usar linguagem de fracasso, vergonha ou culpa. Uma queda é um evento que pode ser compreendido, não uma razão para abandonar a jornada.

### Autonomia do usuário

O usuário controla quais informações registra, quais notificações recebe e quais estratégias deseja utilizar.

### Privacidade desde a concepção

Os registros podem revelar hábitos, saúde, relações e localização. A arquitetura deverá adotar minimização de dados, controle de acesso, criptografia em trânsito e em repouso, políticas de retenção e exclusão, além de medidas compatíveis com a LGPD.

### Limites clínicos

O App-ego é uma ferramenta de autoconhecimento e apoio, não um serviço de diagnóstico ou tratamento. Não deve recomendar interrupção abrupta de substâncias ou medicamentos. Algumas abstinências podem exigir acompanhamento médico. O produto deverá oferecer orientação para buscar profissionais e serviços de saúde quando necessário.

### Notificações responsáveis

- exigir consentimento explícito;
- permitir pausar, silenciar e configurar horários;
- evitar conteúdo sensível na tela bloqueada;
- não enviar alertas excessivos;
- não tratar ausência de registro como prova de consumo;
- não afirmar que prevê recaídas com certeza.

---

## 8. Roadmap proposto

A implementação deverá ocorrer por etapas, validando cada parte antes de avançar.

### Fase 1 — Fundamentos e escopo
- [x] Definir a proposta central do App-ego.
- [x] Desenhar o fluxo inicial de uso.
- [x] Identificar os registros essenciais.
- [x] Levantar referências científicas iniciais.
- [ ] Definir público inicial e comportamentos contemplados.
- [ ] Validar linguagem, limites e requisitos de segurança.

### Fase 2 — Produto mínimo viável (MVP)
- [ ] Autenticação e perfil.
- [ ] Cadastro e edição da meta.
- [ ] Registro de queda.
- [ ] Registro de vontade sem consumo.
- [ ] Histórico pessoal.
- [ ] Privacidade e exclusão de dados.

### Fase 3 — Análise de padrões
- [ ] Classificação de antecedentes.
- [ ] Gráficos por horário, local e contexto.
- [ ] Comparação entre episódios e situações de resistência.
- [ ] Apresentação de padrões com indicação de incerteza.
- [ ] Confirmação ou correção pelo usuário.

### Fase 4 — Prevenção personalizada
- [ ] Criação de planos de enfrentamento.
- [ ] Notificações configuráveis.
- [ ] Acompanhamento após situações de risco.
- [ ] Avaliação das estratégias utilizadas.

### Fase 5 — Validação e evolução
- [ ] Testes de usabilidade.
- [ ] Avaliação de segurança e isolamento dos dados.
- [ ] Avaliação da utilidade dos alertas.
- [ ] Revisão científica e clínica das recomendações.
- [ ] Melhorias baseadas no uso e no feedback dos participantes.

---

## 9. Critérios para avaliar se o App-ego está funcionando

O sucesso não deve ser medido somente por sequências de dias sem consumo.

Indicadores de produto e aprendizado:
- facilidade de registrar uma situação;
- frequência e qualidade dos registros;
- capacidade de reconhecer padrões relevantes;
- proporção de hipóteses aceitas, corrigidas ou rejeitadas pelo usuário;
- estratégias que o usuário relata como úteis;
- utilidade percebida das notificações;
- redução de situações de risco ou de danos, conforme a meta individual;
- confiança do usuário na privacidade e no controle dos dados.

Uma notificação enviada não significa que uma recaída foi evitada. Essa relação precisará ser avaliada com dados apropriados e, se houver pesquisa com participantes, com os cuidados éticos necessários.

---

## 10. Próximas decisões de produto

Antes de iniciar a implementação, precisamos decidir:

1. **Escopo inicial:** o MVP será voltado a dependências de substâncias, comportamentos aditivos ou ambos?
2. **Meta:** o usuário poderá escolher abstinência, redução de danos ou outra meta apropriada?
3. **Identificação de padrões:** quais fatores serão estruturados em opções e quais ficarão em texto livre?
4. **Prevenção:** quais regras poderão gerar notificações e como o usuário controlará esses alertas?
5. **Tecnologia:** definir plataforma, autenticação, banco de dados, notificações e arquitetura de segurança.
6. **Validação:** estabelecer como testar a experiência sem confundir associação estatística com causalidade ou eficácia clínica.

---

## 11. Referências científicas

1. Vafaie N, Kober H. (2022). *Association of Drug Cues and Craving With Drug Use and Relapse: A Systematic Review and Meta-analysis.* JAMA Psychiatry, 79(7), 641–650. https://doi.org/10.1001/jamapsychiatry.2022.1240
2. Robinson TE, Berridge KC. (2025). *The Incentive-Sensitization Theory of Addiction 30 Years On.* Annual Review of Psychology, 76, 29–58. https://doi.org/10.1146/annurev-psych-011624-024031

---

## 12. Status do projeto

**Etapa atual:** concepção, pesquisa inicial e documentação funcional.

**Próximo marco:** fechar o escopo do MVP, validar os fluxos e definir a arquitetura técnica antes de iniciar a implementação.

O App-ego deverá evoluir como um sistema de aprendizado pessoal: compreender o que antecede os momentos difíceis, descobrir o que ajuda a enfrentá-los e transformar esse conhecimento em prevenção prática.
