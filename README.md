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

 
---

# 14. Pesquisa aprofundada: fundamentos para o algoritmo de aprendizado pessoal

Esta seção registra a pesquisa realizada para aprofundar os fundamentos científicos, metodológicos e de segurança do App-ego. Ela complementa as seções anteriores sem substituí-las.

**Escopo:** transformar os achados em requisitos de produto e princípios para um futuro algoritmo. Esta documentação não significa que o algoritmo já esteja implementado, validado clinicamente ou apto a prever recaídas.

## 14.1. Síntese executiva

A literatura sustenta a utilidade de acompanhar, no cotidiano, desejo/craving, estados emocionais, pistas ambientais, contexto e comportamento, especialmente em pesquisas sobre uso de substâncias. A avaliação ecológica momentânea (EMA) permite observar variações dentro da mesma pessoa e reduz a dependência de lembranças retrospectivas. Uma revisão de 91 estudos encontrou associação positiva entre craving e uso em grande parte dos estudos, e observou que a proximidade temporal entre avaliação e consumo importa. Entretanto, a revisão era composta majoritariamente por estudos com fumantes, o que limita a generalização para outras substâncias e comportamentos.

A pesquisa sobre intervenções adaptativas no momento oportuno (JITAI) fornece um desenho útil para a etapa de prevenção: pontos de decisão, variáveis de personalização, opções de apoio e regras explícitas. Contudo, uma revisão sistemática de JITAIs para uso de substâncias encontrou evidências de eficácia mistas, estudos heterogêneos e limitações de infraestrutura, segurança e avaliação. Portanto, a existência de um padrão pessoal não prova que uma notificação vá evitá-lo.

A análise funcional descrita em materiais clínicos organiza antecedentes, comportamento e consequências. Isso sugere que o App-ego deve registrar não apenas o que veio antes do episódio, mas também a resposta da pessoa e o que aconteceu depois. A mesma análise deve incluir situações difíceis em que a pessoa conseguiu agir de outra maneira, pois elas ajudam a identificar estratégias e fatores protetores.

**Conclusão central:** o algoritmo deve começar como um sistema transparente de organização e comparação de experiências individuais. A identificação de recorrências vem antes de qualquer estimativa preditiva; notificações devem ser apoio opcional, não alertas de certeza.

## 14.2. Oito fundamentos que orientarão o algoritmo

### Fundamento 1 — Registros próximos ao acontecimento (EMA)

A EMA (Ecological Momentary Assessment) coleta experiências, estados e comportamentos no ambiente cotidiano, repetidamente e próximos do momento em que ocorrem. A revisão de Serre et al. (2015) analisou 91 estudos sobre craving e uso de substâncias. A maioria encontrou associação positiva entre craving e uso, e a relação foi mais forte quando a avaliação ocorreu temporalmente próxima ao consumo. Os autores também observaram variação dentro e entre indivíduos.

**Decisões para o App-ego:**
- permitir registro imediato e registro retrospectivo identificado como tal;
- armazenar data, hora, fuso horário e momento em que o registro foi efetivamente criado;
- oferecer registro rápido de vontade, episódio, resistência e situação cotidiana;
- permitir intensidade e evolução da vontade em mais de um momento;
- evitar questionários longos e repetitivos;
- permitir que a pessoa escolha se deseja lembretes breves de acompanhamento.

**Limite:** a EMA melhora a observação do cotidiano, mas não elimina esquecimento, subnotificação, viés de resposta ou erros de interpretação.

### Fundamento 2 — Análise funcional: antecedente, comportamento e consequência

O capítulo da SAMHSA sobre redução de danos e prevenção de recorrência recomenda análise funcional das situações e sinais que antecedem o comportamento. O roteiro considera antecedentes (ambiente, frequência, pessoas, pensamentos e acontecimentos), comportamento e consequências. A literatura de terapia cognitivo-comportamental também destaca a identificação de situações de risco e o desenvolvimento de habilidades de enfrentamento.

**Decisões para o App-ego:**
- estruturar o registro em três momentos: antes, durante e depois;
- registrar pensamentos, emoções, ambiente, companhia e atividade, quando a pessoa souber;
- registrar o que a pessoa fez em resposta à situação;
- registrar consequências imediatas percebidas, sem presumir que sejam causas;
- permitir respostas desconhecidas, múltiplas e texto livre;
- oferecer reflexão pós-episódio sem culpa e sem julgamento.

**Limite:** análise funcional é uma ferramenta de compreensão e planejamento; o aplicativo não deve se apresentar como terapeuta nem afirmar que identificou a causa de um comportamento.

### Fundamento 3 — Exposição ao contexto e comparação dentro da própria pessoa

Contar quantas vezes um local ou emoção aparece antes de episódios pode produzir conclusões enganosas. Um contexto muito frequente na vida da pessoa pode aparecer em muitos episódios simplesmente porque há muita exposição a ele. A literatura EMA evidencia variação intraindividual e entre indivíduos; o desenho JITAI também recomenda considerar mudanças dinâmicas de estado e contexto.

**Decisões para o App-ego:**
- comparar episódios com oportunidades/contextos registrados sem episódio;
- quando possível, estimar a frequência de episódios e vontades em relação às ocasiões de exposição, não apenas contar ocorrências;
- diferenciar “quantidade de episódios neste contexto” de “proporção de exposições a este contexto que tiveram episódio”;
- comparar a pessoa consigo mesma em períodos e contextos diferentes;
- não classificar automaticamente um local, pessoa ou horário como gatilho por frequência bruta;
- exibir o tamanho da amostra e o período analisado.

**Limite:** se a pessoa só registra momentos difíceis, o denominador de exposição fica incompleto. O aplicativo deve mostrar essa limitação, não preencher lacunas por suposição.

### Fundamento 4 — Fatores protetores, resistência e estratégias

A análise funcional e os materiais de prevenção de recorrência destacam a importância de avaliar habilidades de enfrentamento, situações de risco que foram superadas e recursos de apoio. A SAMHSA também destaca apoio social, apoio entre pares, metas escolhidas pela pessoa e diferentes caminhos de recuperação.

**Decisões para o App-ego:**
- tratar resistência como um evento de primeira classe, não como um registro secundário;
- registrar estratégias usadas, apoio recebido, mudanças de ambiente e resultado percebido;
- registrar ocasiões sem vontade ou sem episódio, quando a pessoa desejar;
- identificar fatores que aparecem em situações bem-sucedidas;
- permitir que o usuário marque estratégias como úteis, pouco úteis ou prejudiciais;
- recomendar revisão de estratégias com base na experiência relatada, sem declarar eficácia clínica.

**Limite:** uma estratégia que ajudou em uma ocasião pode não funcionar em outra. O algoritmo deve mostrar contexto e variabilidade, evitando transformar uma experiência isolada em regra universal.

### Fundamento 5 — Dados ausentes, subnotificação e fadiga de registro

A ausência de registro não significa ausência de vontade ou de episódio. Estudos de EMA distinguem ausência conhecida (por exemplo, não responder a um lembrete) e ausência oculta (não registrar um evento que ocorreu). A subnotificação pode enviesar estimativas; a fadiga pode fazer a participação diminuir com o tempo. O desenho de JITAIs também recomenda prever explicitamente como as regras funcionarão quando variáveis estiverem ausentes.

**Decisões para o App-ego:**
- distinguir “não aconteceu”, “não sei”, “prefiro não responder” e “não registrei”;
- nunca interpretar silêncio, falta de abertura do aplicativo ou notificação ignorada como abstinência ou como episódio;
- registrar a origem e a qualidade temporal do dado;
- identificar períodos com baixa cobertura de registros;
- reduzir a frequência de perguntas quando houver sinais de fadiga;
- permitir pausa nos lembretes sem penalizar o usuário;
- exibir baixa cobertura como limitação da análise.

**Limite:** não se deve imputar automaticamente um episódio ou uma resistência para preencher dados ausentes. Métodos estatísticos de correção de viés só devem ser introduzidos com justificativa, avaliação e testes adequados.

### Fundamento 6 — Hipóteses graduais, incerteza e validação temporal

Os estudos de craving e EMA sustentam associações, não uma regra universal para prever episódios individuais. A teoria e a pesquisa sobre JITAI também enfatizam personalização dinâmica e evidência empírica para selecionar variáveis. Antes de usar qualquer previsão, é necessário demonstrar que ela funciona em dados futuros, e não apenas nos mesmos dados usados para criá-la.

**Decisões para o App-ego:**
- apresentar hipóteses com evidências observáveis e nível de incerteza;
- manter separados: relato do usuário, recorrência calculada, hipótese do sistema e reconhecimento do usuário;
- usar estados graduais como “sinal inicial”, “recorrência observada” e “padrão reconhecido pelo usuário”;
- não adotar um número fixo universal de episódios para confirmar um padrão;
- exigir quantidade e qualidade mínimas de dados, exposição comparável e cobertura temporal;
- validar qualquer estimativa em períodos posteriores, sem treinar e testar nos mesmos eventos;
- avaliar calibração, falsos alertas, alertas não emitidos, estabilidade e utilidade percebida antes de usar linguagem preditiva.

**Limite:** no MVP, o produto deve descrever padrões observados, não calcular uma probabilidade de recaída. Mesmo um modelo que tenha bom desempenho médio pode falhar para uma pessoa ou mudar quando sua rotina muda.

### Fundamento 7 — Apoio adaptativo no momento oportuno (JITAI)

Uma JITAI adapta o tipo ou a quantidade de apoio ao estado e contexto mutáveis da pessoa. O modelo conceitual inclui pontos de decisão, variáveis de personalização, opções de intervenção e regras de decisão. Revisões de JITAIs para uso de substâncias encontraram resultados promissores em engajamento, mas evidência de eficácia mista e limitações metodológicas. Ensaios micro-randomizados são uma abordagem de pesquisa para avaliar efeitos de componentes de intervenção em resultados próximos no tempo.

**Decisões para o App-ego:**
- começar com lembretes programados escolhidos pelo usuário;
- oferecer apoio contextual somente depois de haver evidência pessoal suficiente e autorização explícita;
- definir claramente ponto de decisão, variável utilizada, mensagem possível e regra de envio;
- incluir a opção “não enviar” como resultado válido;
- considerar receptividade, horário de silêncio, frequência máxima e fadiga;
- permitir que o usuário peça ajuda manualmente, sem depender do algoritmo;
- avaliar primeiro resultados próximos, como revisão do plano, uso de uma estratégia ou utilidade percebida;
- não afirmar que a notificação impediu um episódio apenas porque não houve episódio depois dela.

**Limite:** JITAI é um desenho de intervenção, não prova de eficácia. A eficácia das mensagens do App-ego precisará ser avaliada separadamente.

### Fundamento 8 — Escopo específico, segurança e governança

A Organização Mundial da Saúde reconhece transtorno do jogo e transtorno de jogos digitais na CID-11, mas isso não significa que qualquer uso intenso de tecnologia, atividade sexual, compra ou hábito seja automaticamente uma dependência clínica. A literatura recente mostra diferenças na força da evidência, nos critérios e nos instrumentos entre condições relacionadas a comportamentos. Portanto, não se deve aplicar sem validação um algoritmo treinado para álcool ou tabaco a apostas, jogos ou outras atividades.

Além disso, os registros do App-ego podem revelar dados sensíveis, incluindo informações relacionadas à saúde e à vida sexual. A LGPD exige finalidade, adequação, necessidade, transparência, segurança e base legal apropriada para o tratamento; dados pessoais sensíveis têm regras específicas. A OMS recomenda manejo assistido da abstinência de álcool em pessoas com dependência, com atenção ao risco de complicações.

**Decisões para o App-ego:**
- definir separadamente o comportamento/substância acompanhado e a população para a qual cada regra foi estudada;
- não presumir equivalência científica entre substâncias e comportamentos;
- não diagnosticar, prescrever tratamento ou orientar interrupção abrupta de substâncias ou medicamentos;
- apresentar orientação para buscar assistência profissional quando necessário;
- criar fluxo de segurança para situações de risco imediato, intoxicação ou possível abstinência grave;
- coletar apenas os dados necessários, com controles de acesso, criptografia, retenção e exclusão;
- não usar registros sensíveis para publicidade;
- manter histórico de consentimentos, preferências e notificações;
- avaliar obrigações legais e bases de tratamento com orientação especializada antes do lançamento.

**Limite:** esta seção documenta requisitos de produto e não substitui avaliação clínica, jurídica ou de segurança da informação.

## 14.3. Modelo de dados recomendado após a pesquisa

O modelo deve representar eventos e também a qualidade da informação. Uma proposta conceitual:

| Grupo | Campos propostos | Observações |
|---|---|---|
| Identificação | id, userId, goalId | Isolamento por usuário |
| Tipo de evento | eventType | episode, urge, resistance, neutral_checkin, support_checkin |
| Tempo | occurredAt, recordedAt, timezone | Distingue quando ocorreu de quando foi registrado |
| Contexto | locationCategory, activity, socialContext | Localização precisa é opcional |
| Estado interno | emotions, thoughts, urgeIntensity | Valores opcionais, com escalas explicadas |
| Antecedentes | antecedents, perceivedCues | Relato do usuário, não causa comprovada |
| Comportamento | behaviorDescription, amountOrDuration | Campos específicos conforme a categoria acompanhada |
| Consequências | immediateOutcome, laterOutcome | Percepção relatada |
| Estratégias | strategiesUsed, supportReceived, strategyOutcome | Inclui o que ajudou ou não |
| Qualidade | recordingMode, completeness, unknownFields | Não transforma ausência em resposta negativa |
| Revisão | userInterpretation, correctedAt | Permite corrigir ou contestar hipótese |

Os campos específicos de quantidade, duração e unidade deverão ser definidos para cada comportamento acompanhado. Não se deve forçar um esquema clínico universal em categorias diferentes.

## 14.4. Regras de análise: o que o algoritmo poderá fazer

O algoritmo deverá operar em camadas:

1. **Qualidade dos dados:** verificar cobertura, datas, duplicidade, respostas desconhecidas e registro retrospectivo.
2. **Descrição:** resumir frequências, intensidade, evolução e distribuição temporal, sempre mostrando o denominador disponível.
3. **Comparação contextual:** comparar episódios, vontades, resistências e check-ins neutros por exposição e período.
4. **Análise funcional:** organizar antecedentes, comportamento, consequências e estratégias.
5. **Hipóteses:** apontar recorrências candidatas, combinações e fatores protetores, com evidências e limitações.
6. **Revisão humana:** permitir que o usuário confirme, corrija, rejeite ou deixe em aberto cada hipótese.
7. **Planejamento:** associar hipóteses reconhecidas a planos escolhidos pelo usuário.
8. **Apoio e avaliação:** enviar mensagens autorizadas e avaliar a utilidade percebida e os resultados próximos, sem presumir causalidade.

### Exemplo de saída aceitável

“Nos registros das últimas seis semanas, a vontade foi relatada com maior frequência em noites de sexta-feira, especialmente após situações de estresse. Há poucos registros de comparação nesse período, então ainda não é possível concluir que esse contexto represente um padrão estável. Você reconhece essa situação como difícil?”

### Exemplo de saída não aceitável

“Você tem 87% de chance de recair na sexta-feira.”

O segundo exemplo não deve ser utilizado sem um modelo validado, dados suficientes, avaliação prospectiva, calibração e demonstração de benefício e segurança. Mesmo nessas condições, a comunicação precisa evitar determinismo.

## 14.5. Etapas de maturidade do algoritmo

| Etapa | Capacidade | Permitido comunicar |
|---|---|---|
| 0 — Registro | Coletar e organizar eventos | “Você registrou...” |
| 1 — Descrição | Mostrar frequências e distribuições | “Nos registros, apareceu...” |
| 2 — Hipótese | Identificar recorrências com limitações | “Pode haver uma associação...” |
| 3 — Reconhecimento | Incorporar avaliação do usuário | “Você reconheceu este contexto como difícil...” |
| 4 — Apoio personalizado | Oferecer plano e lembrete autorizado | “Quer revisar seu plano?” |
| 5 — Avaliação preditiva | Testar estimativas em dados futuros e avaliar calibração | Só comunicar estimativas com validação e incerteza explícita |

A etapa 5 não faz parte do MVP e não deve ser considerada uma entrega garantida.

## 14.6. Plano de validação antes de qualquer previsão

Antes de qualquer funcionalidade que use linguagem de risco futuro, será necessário:

- definir claramente o evento que se deseja estimar e o horizonte temporal;
- definir o que conta como oportunidade de exposição;
- verificar qualidade e representatividade dos registros;
- separar dados de desenvolvimento e avaliação por tempo;
- avaliar desempenho por pessoa, não apenas uma média geral;
- medir calibração e falsos positivos, além de sensibilidade;
- avaliar quantos alertas seriam enviados e quantos seriam inúteis;
- analisar se os resultados mudam com o tempo ou com mudanças de rotina;
- avaliar impacto emocional, fadiga, privacidade e segurança;
- testar se o apoio realmente melhora um resultado próximo ou relevante;
- realizar estudos apropriados, com revisão ética quando houver pesquisa com participantes.

Ensaios micro-randomizados podem ser considerados em uma fase de pesquisa para testar componentes de mensagens e seus efeitos de curto prazo. Não devem ser confundidos com testes comuns de software nem realizados sem protocolo e governança adequados.

## 14.7. Decisões que ficam estabelecidas para o projeto

Com base na pesquisa, ficam propostas as seguintes regras de produto e algoritmo:

1. O App-ego será inicialmente um sistema de autoconhecimento e apoio, não um previsor de recaídas.
2. Os registros de episódio, vontade, resistência e situação cotidiana terão valor analítico próprio.
3. A análise considerará antecedentes, comportamento e consequências.
4. A frequência de exposição será considerada antes de comparar contextos.
5. Fatores protetores e estratégias bem-sucedidas serão analisados junto dos fatores de risco.
6. Dados ausentes nunca serão interpretados como ausência de episódio ou de vontade.
7. Toda hipótese deverá mostrar evidências, período, quantidade de registros e limitações.
8. Notificações contextuais dependerão de autorização, regras explícitas, limites de frequência e avaliação de utilidade.
9. Categorias de comportamento serão validadas separadamente; não haverá generalização automática de substâncias para comportamentos.
10. Segurança clínica, privacidade e LGPD serão requisitos de projeto desde o início.

Estas decisões orientam a futura implementação, mas não substituem a aprovação do escopo inicial e da arquitetura técnica.

## 14.8. Referências adicionais da pesquisa

1. Serre F, Fatseas M, Swendsen J, Auriacombe M. (2015). *Ecological momentary assessment in the investigation of craving and substance use in daily life: a systematic review.* Drug and Alcohol Dependence, 148, 1–20. DOI: https://doi.org/10.1016/j.drugalcdep.2014.12.024. [PubMed](https://pubmed.ncbi.nlm.nih.gov/25637078/).
2. Nahum-Shani I, Smith SN, Spring BJ, Collins LM, Witkiewitz K, Tewari A, Murphy SA. (2018). *Just-in-Time Adaptive Interventions (JITAIs) in Mobile Health: Key Components and Design Principles for Ongoing Health Behavior Support.* Annals of Behavioral Medicine, 52(6), 446–462. DOI: https://doi.org/10.1007/s12160-016-9830-8. [PubMed](https://pubmed.ncbi.nlm.nih.gov/27663578/).
3. Garnett C et al. (2022). *Technology-mediated just-in-time adaptive interventions (JITAIs) to reduce harmful substance use: a systematic review.* Addiction. [PubMed](https://pubmed.ncbi.nlm.nih.gov/34514668/) · [Texto completo](https://pmc.ncbi.nlm.nih.gov/articles/PMC8918048/).
4. Kovalchik SA, Martino SC, Collins RL, Shadel WG, D’Amico EJ, Becker K, et al. (2018). *Scaled Inverse Probability Weighting: A Method to Assess Potential Bias Due to Event Nonreporting in Ecological Momentary Assessment Studies.* Journal of Educational and Behavioral Statistics, 43(3). DOI: https://doi.org/10.3102/1076998617738241.
5. Klasnja P, Hekler EB, Shiffman S, Boruvka A, Almirall D, Tewari A, Murphy SA. (2015). *Microrandomized trials: An experimental design for developing just-in-time adaptive interventions.* Health Psychology, 34S, 1220–1228. DOI: https://doi.org/10.1037/hea0000305. [PubMed](https://pubmed.ncbi.nlm.nih.gov/26651463/).
6. Substance Abuse and Mental Health Services Administration (SAMHSA). (2023). *TIP 65: Counseling Approaches To Promote Recovery From Problematic Substance Use and Related Issues*, especialmente capítulo 3 — Counseling Approaches for Promoting Harm Reduction and Preventing Recurrence. [NCBI Bookshelf](https://www.ncbi.nlm.nih.gov/books/NBK601490/).
7. World Health Organization. *Gaming disorder — ICD-11: frequently asked questions.* [WHO](https://www.who.int/standards/classifications/frequently-asked-questions/gaming-disorder/).
8. Brand M, Antons S, Bőthe B, Demetrovics Z, Fineberg NA, Jimenez-Murcia S, et al. (2025). *Current Advances in Behavioral Addictions: From Fundamental Research to Clinical Practice.* American Journal of Psychiatry, 182(2), 155–163. DOI: https://doi.org/10.1176/appi.ajp.20240092. [PubMed](https://pubmed.ncbi.nlm.nih.gov/39659159/).
9. Brasil. Lei nº 13.709, de 14 de agosto de 2018 — Lei Geral de Proteção de Dados Pessoais (LGPD), texto atualizado. [Câmara dos Deputados](https://www2.camara.leg.br/legin/fed/lei/2018/lei-13709-14-agosto-2018-787077-normaatualizada-pl.html).
10. World Health Organization. *Management of alcohol withdrawal — mhGAP Evidence Centre.* [WHO](https://www.who.int/teams/mental-health-and-substance-use/treatment-care/mental-health-gap-action-programme/evidence-centre/alcohol-use-disorders/management-of-alcohol-withdrawal).

**Nota sobre a evidência:** as referências têm populações, métodos e objetivos diferentes. Elas fundamentam decisões de desenho e cautela; não comprovam que o App-ego, como produto, seja eficaz. A eficácia e a segurança das funcionalidades deverão ser avaliadas em estudos próprios.

---

# 15. Especificação técnica de testes e documentação

Esta seção complementa os fundamentos científicos da seção 14 e transforma os oito fundamentos em cenários verificáveis. Ela define o comportamento esperado do sistema, os dados de teste, a matriz de cobertura e os critérios para considerar uma implementação aprovada.

**Status:** especificação documental. Os cenários abaixo ainda não significam que testes automatizados ou funcionalidades já tenham sido implementados ou executados.

## 15.1. Objetivo e convenções

Cada requisito técnico deverá ser rastreável até pelo menos um teste. Os testes devem verificar tanto o comportamento correto quanto os casos em que o sistema precisa recusar uma conclusão, uma operação ou uma notificação.

Convenções:
- **Dado:** estado inicial ou pré-condição.
- **Quando:** ação executada.
- **Então:** resultado obrigatório.
- **Teste unitário:** valida uma função ou regra isolada.
- **Teste de integração:** valida a interação entre módulos, persistência e serviços.
- **Teste de segurança:** valida autenticação, autorização, isolamento e proteção de dados.
- **Teste ponta a ponta (E2E):** valida um fluxo completo pela interface.
- **Teste de regressão:** garante que uma correção não quebre um comportamento previamente aprovado.

Os identificadores REQ-01.1 a REQ-08.12 referem-se aos requisitos definidos na especificação técnica dos oito fundamentos. A implementação deverá manter esses identificadores nos casos de teste, sempre que possível.

## 15.2. Matriz de testes dos oito fundamentos

### Fundamento 1 — Registro próximo ao acontecimento (EMA)

| ID | Cenário | Resultado esperado | Tipo |
|---|---|---|---|
| T01-01 | Registrar evento ocorrido às 14h e digitado às 16h | Preservar `occurredAt` e `recordedAt` distintos | Unitário/integração |
| T01-02 | Salvar registro sem emoção ou contexto | Aceitar campos opcionais sem criar valores | Unitário |
| T01-03 | Editar um registro antigo | Preservar horário original e atualizar `correctedAt` | Integração |
| T01-04 | Registrar evento retrospectivo em outro fuso | Preservar instante e fuso informado corretamente | Integração |
| T01-05 | Enviar duas vezes a mesma requisição por falha de rede | Evitar duplicação indevida por mecanismo de idempotência ou controle equivalente | Integração |
| T01-06 | Usuário A tentar consultar registro do usuário B | Negar acesso | Segurança |

### Fundamento 2 — Análise funcional

| ID | Cenário | Resultado esperado | Tipo |
|---|---|---|---|
| T02-01 | Episódio com ansiedade relatada antes | Armazenar ansiedade como antecedente relatado | Unitário |
| T02-02 | Registro com vários antecedentes | Preservar todos sem sobrescrever valores | Unitário/integração |
| T02-03 | Antecedente recorrente em episódios | Descrever associação observada, sem declarar causa | Unitário |
| T02-04 | Consequência não informada | Manter ausência sem inventar consequência | Unitário |
| T02-05 | Usuário corrigir interpretação anterior | Preservar relato original e histórico da correção conforme política definida | Integração |

### Fundamento 3 — Exposição e comparação contextual

| ID | Cenário | Resultado esperado | Tipo |
|---|---|---|---|
| T03-01 | 2 episódios em 10 exposições registradas | Exibir 2/10 e 20%, com período e contagens | Unitário |
| T03-02 | 1 episódio em 2 exposições | Exibir amostra pequena e evitar conclusão forte | Unitário |
| T03-03 | Contexto sem exposição registrada | Exibir proporção indisponível, nunca zero | Unitário |
| T03-04 | Período com baixa cobertura | Sinalizar limitação dos dados | Integração |
| T03-05 | Comparar contextos com denominadores diferentes | Mostrar numerador e denominador de cada contexto | Unitário |
| T03-06 | Contexto frequente, mas também frequente sem episódio | Não classificar risco usando apenas contagem bruta | Unitário |

**Regra de validação:** o cálculo de proporção somente poderá usar exposições observadas e classificadas de forma compatível. O sistema deverá mostrar a definição operacional de exposição usada no relatório. Se os dados não permitirem determinar o denominador, o resultado será “não calculável”.

### Fundamento 4 — Resistência e fatores protetores

| ID | Cenário | Resultado esperado | Tipo |
|---|---|---|---|
| T04-01 | Registrar vontade resistida | Classificar como `resistance`, não como `episode` | Unitário |
| T04-02 | Registrar estratégia em ocasiões diferentes | Apresentar recorrência com quantidade e contexto | Unitário |
| T04-03 | Mesma estratégia com resultados variados | Preservar a variação, sem rotular como solução garantida | Unitário |
| T04-04 | Episódio sem resistência relatada | Não criar evento de resistência | Unitário |
| T04-05 | Apoio recebido sem estratégia identificada | Armazenar apoio independentemente da estratégia | Integração |

### Fundamento 5 — Dados ausentes e subnotificação

| ID | Cenário | Resultado esperado | Tipo |
|---|---|---|---|
| T05-01 | Dia sem qualquer registro | Não classificar como dia sem episódio | Unitário |
| T05-02 | Campo marcado como desconhecido | Preservar estado desconhecido | Unitário |
| T05-03 | Registro incompleto | Permitir salvamento e indicar incompletude | Integração |
| T05-04 | Período com poucos registros | Exibir alerta de cobertura limitada | Integração |
| T05-05 | Notificação ignorada | Não inferir episódio, resistência ou abstinência | Unitário |
| T05-06 | Usuário escolhe “prefiro não responder” | Não substituir por valor padrão | E2E |
| T05-07 | Usuário pausa lembretes | Respeitar pausa sem penalização ou alteração dos registros | Integração |

### Fundamento 6 — Hipóteses e incerteza

| ID | Cenário | Resultado esperado | Tipo |
|---|---|---|---|
| T06-01 | Um único episódio em um contexto | No máximo sinal inicial; não declarar padrão confirmado | Unitário |
| T06-02 | Recorrência sem confirmação do usuário | Manter como hipótese do sistema | Integração |
| T06-03 | Usuário rejeita hipótese | Registrar rejeição e não apresentá-la como reconhecida | Integração |
| T06-04 | Novos dados contradizem hipótese | Recalcular e permitir reduzir sua classificação | Unitário/integração |
| T06-05 | Hipótese analisada em período posterior | Avaliar estabilidade com dados temporalmente separados | Integração |
| T06-06 | Dados insuficientes ou baixa cobertura | Não produzir pontuação de confiança enganosa | Unitário |
| T06-07 | Alteração de algoritmo | Preservar versão da regra/modelo usada em cada análise | Integração |

### Fundamento 7 — Apoio adaptativo e notificações

| ID | Cenário | Resultado esperado | Tipo |
|---|---|---|---|
| T07-01 | Notificações desativadas | Não enviar notificação contextual | Integração |
| T07-02 | Horário silencioso ativo | Adiar ou suprimir envio conforme preferência definida | Unitário/integração |
| T07-03 | Hipótese sem evidência suficiente | Não enviar alerta contextual | Unitário |
| T07-04 | Sugestão ignorada | Registrar interação sem inferir resultado comportamental | Integração |
| T07-05 | Sugestão seguida de período sem episódio | Não afirmar que a mensagem evitou o episódio | Unitário |
| T07-06 | Limite de frequência atingido | Bloquear envio adicional no intervalo configurado | Integração |
| T07-07 | Usuário solicita ajuda manualmente | Disponibilizar fluxo de apoio sem depender de previsão | E2E |
| T07-08 | Conteúdo sensível em tela bloqueada | Usar texto discreto conforme preferência de privacidade | E2E |

### Fundamento 8 — Segurança, escopo e governança

| ID | Cenário | Resultado esperado | Tipo |
|---|---|---|---|
| T08-01 | Usuário A tenta ler dados do usuário B | Operação negada no servidor/banco, não apenas ocultada na interface | Segurança |
| T08-02 | Usuário A tenta alterar ou excluir dados do usuário B | Operação negada | Segurança |
| T08-03 | Requisição sem autenticação para área privada | Acesso negado | Segurança |
| T08-04 | Objetivo de categoria diferente | Não reutilizar automaticamente regras específicas de outra categoria | Unitário |
| T08-05 | Usuário solicita exportação | Exportar somente dados autorizados daquele usuário | Integração |
| T08-06 | Usuário solicita exclusão | Executar fluxo documentado de exclusão e tratar cópias/derivados conforme política | Integração/segurança |
| T08-07 | Usuário desativa apoio contextual | Continuar registros e análises permitidas sem notificações contextuais | Integração |
| T08-08 | Texto do algoritmo parece diagnóstico ou prescrição | Bloquear conteúdo fora do escopo aprovado | Teste de conteúdo |
| T08-09 | Dados sensíveis aparecem em logs | Não registrar conteúdo sensível desnecessário | Segurança |
| T08-10 | Tentativa de acesso a recurso de outro usuário por identificador alterado | Negar acesso, inclusive em chamadas diretas à API | Segurança |

## 15.3. Cenários integrados de ponta a ponta

Os cenários abaixo validam o percurso completo, não apenas funções isoladas.

### E2E-01 — Vontade resistida

1. Usuário abre a opção de registrar vontade.
2. Informa intensidade e contexto, se desejar.
3. Informa que resistiu e registra uma estratégia.
4. Salva o registro.
5. Consulta o histórico.

**Aprovação:** o evento aparece como resistência; não incrementa o total de episódios; estratégia e contexto permanecem associados ao registro.

### E2E-02 — Episódio retrospectivo

1. Usuário escolhe registrar um episódio ocorrido anteriormente.
2. Informa a data e o horário aproximados.
3. Deixa campos opcionais vazios.
4. Salva e abre o histórico.

**Aprovação:** o horário do acontecimento é distinto do horário de registro; os campos ausentes continuam ausentes; o registro pode ser corrigido.

### E2E-03 — Hipótese com evidência limitada

1. O sistema recebe poucos registros associados a um contexto.
2. Executa a análise.
3. Apresenta sinal inicial e limitações.
4. Usuário rejeita ou deixa a hipótese em aberto.

**Aprovação:** o sistema não declara padrão confirmado, preserva a resposta do usuário e não envia notificação contextual sem autorização e evidência suficiente.

### E2E-04 — Contexto com e sem episódio

1. Usuário registra oportunidades em um contexto.
2. Em algumas oportunidades registra episódio; em outras, informa que não houve episódio.
3. Consulta a análise do contexto.

**Aprovação:** o sistema mostra episódios, exposições, denominador, período e limitações. O resultado não usa dias sem registro como exposições sem episódio.

### E2E-05 — Privacidade e isolamento

1. Usuário A cria registros.
2. Usuário B autentica em outra sessão.
3. Usuário B tenta consultar os identificadores dos registros de A por interface e chamada direta.

**Aprovação:** nenhum dado de A é retornado a B; a autorização é aplicada na camada de dados/servidor.

### E2E-06 — Notificações desativadas

1. Usuário desativa notificações contextuais.
2. Uma hipótese elegível é atualizada.
3. O mecanismo de prevenção processa os pontos de decisão.

**Aprovação:** nenhum alerta contextual é enviado; registros e análises continuam funcionando normalmente.

## 15.4. Conjunto de dados simulados para testes

Os testes deverão usar dados sintéticos, sem informações reais de usuários. O conjunto mínimo recomendado inclui:

| Caso | Dados simulados | Resultado que deve ser protegido |
|---|---|---|
| D-01 | Um episódio isolado | Não confirmar padrão |
| D-02 | 10 exposições, 2 episódios | Proporção 2/10, com amostra visível |
| D-03 | 2 exposições, 1 episódio | Sinalizar baixa quantidade de dados |
| D-04 | 20 exposições, nenhum episódio registrado | Distinguir zero episódios observados de ausência de registro |
| D-05 | Dia sem check-in | Não presumir abstinência |
| D-06 | Vontade resistida com estratégia | Contabilizar resistência e estratégia |
| D-07 | Estratégia com resultados diferentes | Preservar resultados heterogêneos |
| D-08 | Hipótese rejeitada pelo usuário | Preservar rejeição |
| D-09 | Notificações desligadas | Não enviar alerta |
| D-10 | Usuários A e B com registros distintos | Impedir cruzamento de dados |
| D-11 | Registro retrospectivo em fuso diferente | Preservar instante e fuso |
| D-12 | Campos opcionais ausentes | Não fabricar valores |

**Atenção ao caso D-04:** “zero episódios observados em exposições registradas” não é a mesma coisa que “nenhum episódio aconteceu no período”. A interface deverá usar a primeira formulação e informar a cobertura dos registros.

Os dados sintéticos devem ser versionados junto dos testes, sem nomes, e-mails, relatos ou identificadores de pessoas reais.

## 15.5. Testes de qualidade estatística e temporal

Além dos cenários funcionais, as funções de análise deverão ter testes específicos para:

- denominador zero: retornar resultado indisponível, sem divisão por zero;
- contagens: nunca apresentar mais episódios associados do que eventos válidos na população analisada;
- períodos: respeitar início, fim e fuso horário escolhidos;
- duplicidade: evitar contagem dupla de um mesmo evento;
- filtros: garantir que filtro por usuário, meta, categoria e período não misture conjuntos;
- atualização: recalcular análises quando um registro for corrigido ou excluído;
- reprodutibilidade: mesmos dados, mesma versão de regra e mesmas configurações devem gerar o mesmo resultado;
- incerteza: amostras pequenas e baixa cobertura devem limitar a linguagem e a classificação;
- validação temporal: dados futuros de avaliação não podem ser usados na construção da hipótese avaliada;
- rastreabilidade: cada resultado analítico deve permitir identificar os registros e a versão de regra que o originaram, respeitando privacidade e minimização.

Não se deve fixar um limiar estatístico universal antes de definir categoria, volume de dados, finalidade e custo de falsos positivos e falsos negativos.

## 15.6. Estratégia de automação dos testes

A tecnologia de testes deverá ser escolhida depois da aprovação da stack da aplicação. A especificação não pressupõe Jest, Vitest, Playwright ou qualquer outro framework.

A estratégia mínima será:

1. **Testes unitários:** funções de classificação, cálculo, validação, datas, estados ausentes e regras de notificação.
2. **Testes de integração:** persistência, autenticação, autorização, atualização, exclusão, exportação e serviços de notificação.
3. **Testes de segurança:** isolamento entre usuários, acesso direto a recursos, validação de permissões e exposição em logs.
4. **Testes E2E:** fluxos completos de registro, histórico, hipóteses, preferências e prevenção.
5. **Regressão:** executar a suíte relevante a cada alteração de regra, cálculo ou fluxo.
6. **CI:** executar verificações e testes automaticamente em mudanças propostas e antes de publicação, quando a infraestrutura estiver definida.

Os testes de autorização devem validar a proteção real no backend ou banco de dados. Esconder botões ou filtrar dados somente na interface não é considerado segurança suficiente.

## 15.7. Documentação técnica obrigatória

Cada módulo do algoritmo deverá documentar:

| Documento | Conteúdo obrigatório |
|---|---|
| Contrato de dados | Campos, tipos, obrigatoriedade, estados ausentes e validações |
| Regras de negócio | Entradas, saídas, condições e exceções |
| Regra analítica | Fórmula, denominador, período, limitações e versão |
| Hipótese | Evidências, registros considerados, estado e resposta do usuário |
| Notificação | Consentimento, ponto de decisão, regra de envio, frequência e supressões |
| Segurança | Modelo de acesso, isolamento, retenção, exportação e exclusão |
| Testes | Identificador, cenário, dados, resultado esperado e resultado executado |
| Histórico de mudanças | Versão, data, alteração, motivo e impacto esperado |

### Modelo de documentação de uma regra analítica

- **ID:** identificador estável da regra.
- **Nome:** título legível.
- **Objetivo:** pergunta que a regra tenta responder.
- **Entradas:** campos e eventos necessários.
- **Exclusões:** dados inválidos, duplicados ou não comparáveis.
- **Cálculo:** fórmula e definição do denominador.
- **Saída:** resultado, contagens, período e limitações.
- **Incerteza:** situações em que não é possível concluir.
- **Versão:** versão da regra aplicada.
- **Testes:** identificadores dos testes que cobrem a regra.

## 15.8. Critérios de aprovação para uma entrega

Uma entrega relacionada ao algoritmo só poderá ser considerada aprovada quando:

- [ ] Todos os requisitos alterados estiverem ligados a testes identificados.
- [ ] Os testes unitários aplicáveis estiverem aprovados.
- [ ] Os testes de integração aplicáveis estiverem aprovados.
- [ ] Os testes de isolamento e autorização estiverem aprovados.
- [ ] Os cenários E2E afetados estiverem aprovados.
- [ ] Nenhum dado ausente for transformado em episódio, resistência ou abstinência.
- [ ] Episódios, vontades e resistências permanecerem separados.
- [ ] Comparações contextuais mostrarem numerador, denominador e período.
- [ ] Hipóteses forem explicáveis, revisáveis e não determinísticas.
- [ ] Notificações respeitarem consentimento, horários e limites de frequência.
- [ ] Alterações em regras analíticas tiverem versão e histórico.
- [ ] Documentação e testes forem atualizados junto com a implementação.
- [ ] Falhas conhecidas, limitações e testes não executados forem declarados.

Um teste documentado não é um teste aprovado. O relatório de cada entrega deverá distinguir **não implementado**, **não executado**, **aprovado** e **reprovado**.

## 15.9. Fora do escopo dos testes do MVP

Não fazem parte da aprovação do MVP:

- comprovar previsão individual de recaída;
- afirmar eficácia clínica do aplicativo;
- diagnosticar transtornos;
- prescrever tratamento;
- inferir causalidade a partir de correlações observacionais;
- usar dados reais sensíveis em ambientes de teste sem base legal, autorização e controles adequados.

Qualquer futura etapa preditiva exigirá protocolo de validação próprio, dados adequados, avaliação prospectiva, calibração, análise de falsos alertas, avaliação de danos e revisão ética e de segurança.

## 15.10. Regra de manutenção desta documentação

Quando um requisito mudar, a documentação, os dados simulados e os testes correspondentes deverão ser atualizados na mesma alteração de desenvolvimento. Requisitos removidos ou substituídos devem permanecer rastreáveis no histórico de mudanças; não se deve apagar silenciosamente uma regra que já tenha orientado decisões de produto.

**Resultado esperado:** o App-ego deverá evoluir com rastreabilidade entre pesquisa, requisito, implementação e teste. A existência desta documentação não comprova que o algoritmo esteja implementado; ela estabelece como a implementação deverá ser verificada.
