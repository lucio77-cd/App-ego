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


---

# 13. Arquitetura e organização do código

Esta seção complementa a documentação funcional e científica acima. **As seções anteriores deste README devem ser preservadas sem alterações.**

O objetivo da arquitetura é evitar que o projeto concentre funcionalidades em poucos arquivos grandes, misture interface com regras de negócio ou crie dependências que tornem mudanças arriscadas. O código será organizado em pastas e subpastas por responsabilidade, com módulos funcionais independentes.

## 13.1. Abordagem arquitetural

A proposta é utilizar uma **arquitetura de monólito modular**, organizada por funcionalidades (*Feature-Based Architecture*) e separação de responsabilidades.

Isso significa:
- uma aplicação e uma base de código;
- módulos funcionais com responsabilidades bem definidas;
- regras de negócio separadas da interface;
- acesso a dados concentrado em serviços ou repositórios;
- possibilidade de testar e evoluir cada módulo sem comprometer os demais.

Microserviços não são necessários nesta fase. A arquitetura poderá evoluir quando houver uma necessidade concreta, sem antecipar complexidade operacional.

## 13.2. Estrutura de pastas proposta

A estrutura abaixo é o padrão de organização planejado. Ela representa a arquitetura desejada, não arquivos que já tenham sido implementados.

```text
app-ego/
│
├── public/                           # Arquivos públicos estáticos
│   ├── images/
│   ├── icons/
│   └── fonts/
│
├── docs/                             # Documentação do projeto
│   ├── pesquisa/
│   │   ├── artigos-cientificos.md
│   │   ├── fundamentacao-teorica.md
│   │   └── referencias.md
│   │
│   ├── arquitetura/
│   │   ├── estrutura-do-projeto.md
│   │   ├── modelo-de-dados.md
│   │   ├── fluxo-do-aplicativo.md
│   │   └── seguranca.md
│   │
│   └── produto/
│       ├── requisitos.md
│       └── roadmap.md
│
├── src/                              # Código-fonte da aplicação
│   │
│   ├── app/                          # Inicialização e composição
│   │   ├── routes/
│   │   ├── providers/
│   │   ├── layouts/
│   │   └── config/
│   │
│   ├── components/                   # Componentes compartilhados
│   │   ├── ui/
│   │   ├── forms/
│   │   ├── charts/
│   │   ├── feedback/
│   │   └── navigation/
│   │
│   ├── features/                     # Módulos por funcionalidade
│   │   ├── authentication/
│   │   │   ├── components/
│   │   │   ├── hooks/
│   │   │   ├── services/
│   │   │   └── pages/
│   │   │
│   │   ├── onboarding/
│   │   │   ├── components/
│   │   │   ├── forms/
│   │   │   ├── services/
│   │   │   └── pages/
│   │   │
│   │   ├── goals/
│   │   │   ├── components/
│   │   │   ├── hooks/
│   │   │   ├── services/
│   │   │   └── pages/
│   │   │
│   │   ├── dashboard/
│   │   │   ├── components/
│   │   │   └── pages/
│   │   │
│   │   ├── episodes/
│   │   │   ├── components/
│   │   │   ├── forms/
│   │   │   ├── hooks/
│   │   │   ├── services/
│   │   │   └── pages/
│   │   │
│   │   ├── urges/
│   │   │   ├── components/
│   │   │   ├── forms/
│   │   │   ├── services/
│   │   │   └── pages/
│   │   │
│   │   ├── patterns/
│   │   │   ├── components/
│   │   │   ├── analysis/
│   │   │   ├── services/
│   │   │   └── pages/
│   │   │
│   │   ├── prevention/
│   │   │   ├── components/
│   │   │   ├── plans/
│   │   │   ├── services/
│   │   │   └── pages/
│   │   │
│   │   ├── notifications/
│   │   │   ├── components/
│   │   │   ├── rules/
│   │   │   └── services/
│   │   │
│   │   └── settings/
│   │       ├── components/
│   │       ├── services/
│   │       └── pages/
│   │
│   ├── core/                         # Regras centrais e independentes
│   │   ├── domain/
│   │   ├── algorithms/
│   │   ├── validation/
│   │   └── errors/
│   │
│   ├── services/                     # Integrações compartilhadas
│   │   ├── database/
│   │   ├── storage/
│   │   ├── analytics/
│   │   └── notifications/
│   │
│   ├── hooks/                        # Hooks compartilhados
│   ├── utils/                        # Funções auxiliares pequenas
│   ├── types/                        # Tipos compartilhados
│   ├── constants/                    # Constantes globais
│   └── styles/                       # Estilos globais
│
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
│
├── .env.example
├── .gitignore
├── package.json
├── README.md
└── arquivos de configuração do framework
```

A estrutura real poderá incluir arquivos de configuração adicionais exigidos pelo framework escolhido. Em uma aplicação Vite, por exemplo, o arquivo `index.html` fica na raiz do projeto e funciona como ponto de entrada da aplicação; não deve ser colocado em `public/`.

## 13.3. Responsabilidade das camadas

| Pasta | Responsabilidade |
|---|---|
| `app/` | Inicialização, rotas, layouts e configuração da aplicação |
| `components/` | Componentes visuais genéricos e reutilizáveis |
| `features/` | Funcionalidades e fluxos próprios de cada módulo |
| `core/` | Entidades, regras de domínio, validações e algoritmos centrais |
| `services/` | Integrações compartilhadas com banco, armazenamento e serviços externos |
| `hooks/` | Hooks reutilizáveis entre funcionalidades |
| `utils/` | Funções auxiliares sem regra de negócio complexa |
| `types/` | Tipos e contratos compartilhados |
| `constants/` | Valores constantes compartilhados |
| `styles/` | Estilos globais e tokens visuais |
| `tests/` | Testes unitários, de integração e ponta a ponta |
| `docs/` | Pesquisa, decisões, arquitetura e documentação do produto |

## 13.4. Responsabilidade dos módulos funcionais

### authentication — autenticação
Responsável por login, sessão, encerramento de sessão, recuperação de acesso e proteção das áreas privadas.

### onboarding — primeiro acesso
Responsável por apresentar o aplicativo, coletar as informações iniciais necessárias e orientar a configuração da jornada.

### goals — metas
Responsável por criar, consultar e atualizar a meta que o usuário deseja acompanhar, incluindo a estratégia escolhida.

### dashboard — painel inicial
Responsável por apresentar progresso, resumos, atalhos e informações relevantes. Não deve concentrar regras de análise ou consultas dispersas ao banco.

### episodes — episódios de queda
Responsável por registrar, editar e consultar episódios, incluindo data, horário, local, contexto e antecedentes relatados. Não executa a análise global de padrões.

### urges — vontades e situações de risco
Responsável por registrar vontade ou craving, intensidade, contexto, estratégias utilizadas e resultado, inclusive quando não houve consumo.

### patterns — identificação de padrões
Responsável por organizar e analisar os registros, identificar recorrências e apresentar hipóteses com evidências e incerteza explícitas.

### prevention — prevenção personalizada
Responsável por transformar padrões avaliados pelo usuário em planos de enfrentamento, estratégias e acompanhamento dos resultados.

### notifications — notificações
Responsável por regras de envio, agendamento, preferências, consentimento e histórico das notificações. Deve respeitar os horários e controles definidos pelo usuário.

### settings — configurações
Responsável por preferências, privacidade, segurança, notificações, exportação e solicitações de exclusão de dados.

## 13.5. Organização interna do módulo de padrões

O módulo `patterns/` é estratégico e deve manter cada análise separada. A proposta inicial é:

```text
patterns/
├── components/
├── analysis/
│   ├── analyze-time.ts
│   ├── analyze-location.ts
│   ├── analyze-emotions.ts
│   ├── analyze-context.ts
│   ├── analyze-combinations.ts
│   ├── compare-outcomes.ts
│   ├── calculate-confidence.ts
│   └── generate-patterns.ts
├── services/
└── pages/
```

Cada analisador terá uma responsabilidade delimitada. A combinação dos resultados será feita por uma camada coordenadora. Os algoritmos devem ser independentes de componentes visuais e de tecnologias específicas de banco de dados.

A análise deverá distinguir recorrência de causalidade, considerar a frequência de exposição aos contextos e comparar episódios com situações em que houve vontade sem consumo ou resistência. A quantidade de registros, a qualidade dos dados e a incerteza devem acompanhar as hipóteses apresentadas.

## 13.6. Como os módulos se relacionam

Fluxo conceitual de dados:

```mermaid
flowchart TD
    A[Usuário] --> B[episodes / urges]
    B --> C[Serviços de registros]
    C --> D[(Banco de dados)]
    D --> E[patterns]
    E --> F[Identificação de padrões]
    F --> G[prevention]
    G --> H[Plano personalizado]
    H --> I[notifications]
    I --> A
    A --> J[Feedback sobre a estratégia]
    J --> D
```

Regras de dependência:
- Os módulos de registro não dependem dos algoritmos de análise.
- O módulo de padrões consome registros por contratos e serviços definidos.
- O módulo de prevenção consome hipóteses e padrões, sem reimplementar sua análise.
- O módulo de notificações recebe planos e regras autorizados; não decide sozinho que o usuário está prestes a recair.
- A interface não acessa diretamente o banco de dados.
- O armazenamento não deve ser responsável por decidir regras clínicas ou de produto.

## 13.7. Padrões obrigatórios de desenvolvimento

1. Cada arquivo deve ter uma responsabilidade principal e um escopo compreensível.
2. Componentes visuais não devem executar consultas diretas ao banco.
3. Formulários e validações devem ser separados quando tiverem lógica própria.
4. Algoritmos devem ser independentes da interface.
5. Consultas e gravações devem ficar em serviços ou repositórios definidos.
6. Tipos e contratos devem ser explícitos, evitando estruturas de dados improvisadas.
7. Funcionalidades compartilhadas devem ser reutilizadas sem criar dependências circulares.
8. Evitar arquivos genéricos e concentradores, como `helpers.ts`, `functions.ts` ou `everything.ts`.
9. Quando um arquivo crescer e acumular responsabilidades, dividir por função, não apenas por quantidade de linhas.
10. Cada módulo deve ter testes proporcionais à sua responsabilidade.
11. Erros, estados de carregamento e ausência de dados devem ser tratados de forma consistente.
12. Não criar abstrações, serviços ou dependências antes de existir uma necessidade real.
13. Mudanças em um módulo não devem exigir alterações internas em módulos não relacionados.
14. Dados sensíveis devem ser tratados conforme as regras de segurança e privacidade do projeto.

O objetivo não é impor um limite artificial de linhas por arquivo, mas evitar concentração de responsabilidades e dependências difíceis de manter.

## 13.8. Estratégia de testes

- **Unitários:** validar funções, regras de domínio, cálculos e algoritmos isoladamente.
- **Integração:** verificar comunicação entre módulos, serviços e persistência.
- **Ponta a ponta (E2E):** validar os fluxos reais do usuário, do registro à prevenção.
- **Segurança:** testar autenticação, autorização, isolamento entre usuários e proteção de dados sensíveis.

Os algoritmos de padrões devem possuir cenários de teste com dados controlados, incluindo amostras pequenas, dados ausentes, contextos recorrentes sem queda e situações de resistência.

## 13.9. Ordem de implementação da arquitetura

1. Fundação do projeto, configurações, padrões de código e testes.
2. Autenticação, autorização e segurança.
3. Onboarding e metas.
4. Registro de episódios de queda.
5. Registro de vontades e situações de resistência.
6. Histórico e painel inicial.
7. Identificação de padrões e apresentação de hipóteses.
8. Planos personalizados de prevenção.
9. Notificações configuráveis e acompanhamento.
10. Validação, testes e evolução contínua.

A implementação deve ser incremental. Não é necessário criar antecipadamente todas as pastas e arquivos vazios; cada módulo será estruturado quando sua etapa começar.

## 13.10. Tecnologia: decisão pendente

A combinação **React + TypeScript + Vite + Firebase** foi considerada como uma opção para a implementação, mas ainda precisa ser formalmente aprovada antes da criação dos arquivos de configuração e da estrutura executável.

A escolha deverá considerar:
- experiência de desenvolvimento e manutenção;
- autenticação e isolamento dos dados;
- persistência segura de registros sensíveis;
- suporte a notificações;
- testes automatizados;
- hospedagem e custos;
- possibilidade de evoluir a análise de padrões sem acoplar o código ao fornecedor.

Se Vite for escolhido, sua documentação oficial confirma o suporte ao template React com TypeScript e esclarece que o `index.html` é o ponto de entrada na raiz e que a transformação de TypeScript não substitui a verificação de tipos. Por isso, a checagem de tipos deverá fazer parte dos scripts de validação do projeto.

Referências técnicas:
- [Vite — Getting Started](https://vite.dev/guide/)
- [Vite — Features: TypeScript](https://vite.dev/guide/features.html)

---

**Status da arquitetura:** proposta documentada; estrutura ainda não implementada no repositório. A próxima decisão é aprovar a tecnologia e o escopo técnico do MVP antes de criar a aplicação.
