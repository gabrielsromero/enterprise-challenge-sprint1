# Centro Inteligente de Monitoramento de Ativos Rodoviários (CMA)

**Enterprise Challenge 2026 · Motiva × FIAP · Sprint 1**

> Esta Sprint é de **pesquisa e documentação**. Não há entrega de código funcional, conforme o enunciado.

---

## 1. Equipe

| Nome | RM |
|---|---|
| Gabriel Storer Romero | **575479** |

---

## 2. Descrição do problema e do contexto do desafio

### 2.1 O que a Motiva descreveu

A Motiva opera rodovias com um parque de equipamentos eletrônicos distribuído por praças de pedágio, bases operacionais e pontos da via: câmeras de monitoramento, painéis de mensagem variável, totens de emergência, sensores de tráfego, estações meteorológicas e sistemas de pesagem e arrecadação.

O desafio apresentado tem duas partes. A primeira é que os dados desses ativos estão espalhados em sistemas, relatórios e planilhas diferentes. A segunda é mais difícil, e é a frase que orientou este projeto:

> **"Um alarme técnico nem sempre representa, isoladamente, a prioridade real de atendimento."**

O enunciado complementa: um equipamento pode apresentar diversos alarmes sem representar risco imediato, enquanto outro, **aparentemente estável, pode apresentar sinais de degradação capazes de comprometer uma operação crítica**.

E a pergunta central do Challenge é: **como transformar dados de condição de ativos rodoviários em decisões de manutenção preditiva, rastreáveis e orientadas por risco.** As três palavras importam, e este projeto responde a cada uma: **preditiva** no item 4, **rastreável** no item 6, **orientada por risco** no item 6.4.

### 2.2 A tese deste projeto

> **O equipamento que para é fácil de achar: o alarme toca e a equipe vai.** O problema recorrente é outro. É o equipamento que continua ligado, continua respondendo e continua entregando número, **só que o número está saindo do padrão aos poucos**.
>
> A proposta não é esperar a divergência ficar grande para então mandar alguém verificar. É **detectar cedo, assim que o desvio começa**, e disparar verificação dirigida naquele sensor.
>
> **O CMA não mede exatidão, mede mudança. Ele não substitui a verificação metrológica: ele diz quando chamar a verificação.**

**E a segunda metade da tese, que trata da fila:**

> Quando vários equipamentos divergem ao mesmo tempo, **o pior índice não é o primeiro da fila.** Primeiro saem os que pararam de medir ou estão fora do limite legal, porque esses não têm grau, têm estado. O resto é ordenado por **consequência vezes urgência**, e urgência é tanto o que já está errado hoje quanto o que vai estar dentro do horizonte. E **cada posição vem com a explicação do porquê**, para quem recebe conseguir avaliar em vez de obedecer.

### 2.3 Uma propriedade do projeto que vale declarar desde o início

**O modelo é auto-referenciado.** A referência de cada equipamento é **medida por ele mesmo**, no período logo após a calibração aprovada, em vez de ser consultada numa tabela nacional ou numa média de literatura. Para o peso real de eixo direcional por classe no Brasil, essas tabelas não existem, e mesmo que existissem não serviriam, porque **cada trecho tem uma frota diferente passando**.

**Consequência prática: o índice de saúde de um equipamento recém-instalado sai no trigésimo primeiro dia.** Trinta para construir a referência, e no trigésimo primeiro o primeiro índice.

**O que não sai em 31 dias é a criticidade.** A exposição do SCA é medida em dias de neblina por ano, e isso exige um ano de observação ou climatologia da região. **O índice é auto-referenciado; a criticidade não é**, e os itens 6.4 e 6.12 declaram de onde cada fator vem.

### 2.4 O escopo escolhido, e o critério

Dos equipamentos apresentados no kickoff, o projeto monitora **três ativos**, escolhidos por um critério único: **são os equipamentos cuja falha não aparece como parada, e sim como medição errada.**

| Ativo | Por que ele está no escopo |
|---|---|
| **HS WIM** · pesagem em movimento | deriva de calibração é o modo de falha dominante, e dá para detectar pelo próprio dado operacional |
| **SCA** · estação meteorológica | deriva de sensor, e é quem aciona a operação comboio em neblina |
| **SAT** · analisador de tráfego | o laço indutivo perde sensibilidade e passa a contar errado sem parar |

**Esses três ativos pertencem à mesma família de degradação, a metrológica**, e é isso que permite tratá-los com um modelo único.

**Ficaram fora, e por quê:** painel de mensagem variável, totem de emergência e **câmera de monitoramento**, por falharem de forma visível, já que LED apagado, botão mudo e imagem fora de foco aparecem para quem olha; pedágio tradicional e pórtico de fluxo livre, por terem consequência predominantemente financeira.

**E a rede de comunicação tem um papel próprio, que não é de ativo monitorado.** Ela é **fornecedor de contexto**: quando o enlace cai, vários ativos silenciam ao mesmo tempo **sem terem quebrado**, e um centro de monitoramento que não souber disso gera alarme falso em massa. A rede entra no CMA para **impedir esse alarme falso**, e não para disputar posição na fila de manutenção. Ela não tem invariante, não tem índice de saúde e não entra na priorização. A seção 3.1.2 explica o ativo e a 6.12 declara a limitação.

---

## 3. Resultados das três frentes de pesquisa

### Onde cada frente foi respondida

As três frentes não têm o mesmo tamanho nesta seção, e isso é deliberado. **A Frente 1 é pesquisa de contexto e não tem outro lugar no README, então ela está inteira aqui.** As Frentes 2 e 3 produziram o modelo, a arquitetura e as regras de decisão, que são **itens próprios do README** pedidos pelo enunciado. Repetir o conteúdo aqui e lá dobraria o documento.

| Frente | Opções declaradas | Onde está o resultado |
|---|---|---|
| **1 · Contexto e problema** | **A** e **C** | **nesta seção, 3.1** |
| **2 · Base técnica e organização dos dados** | **A** e **C** | **item 4** · dados e indicadores |
| **3 · Arquitetura e inteligência de decisão** | **A**, **B** e **C** | **itens 5, 6 e 7** · diagrama, regras e painel |

---

### 3.1 Frente 1 · Contexto e problema

#### 3.1.1 O parque de equipamentos de uma rodovia concedida

Uma rodovia moderna não é só asfalto. Ela opera sobre uma camada de equipamentos eletrônicos que coletam dados, avisam o motorista e alimentam o Centro de Controle Operacional. O kickoff da Motiva apresenta esse parque: câmeras de monitoramento (CFTV), painéis de mensagem variável (PMV), totens de emergência (Callbox), sensores de tráfego (SAT) e estações meteorológicas (SCA), além dos sistemas de arrecadação, que incluem o pedágio tradicional, os pórticos de fluxo livre e a pesagem em movimento em alta velocidade (HS WIM) **[26]**.

**Esse parque não é opcional.** A Resolução ANTT nº 6.000/2022 determina que a concessionária implante e operacionalize, no mínimo, centro de controle operacional, equipamentos e veículos da administração e sistemas de controle e monitoração de tráfego **[1]**. E especifica que, no controle e monitoração de tráfego, a concessionária deve manter os sistemas de **sensoriamento de tráfego veicular, painéis de mensagens variáveis e sensoriamento meteorológico**, com a obrigação de **transmitir dados para o centro de controle operacional em tempo real** **[1]**.

O tamanho disso na prática aparece nos números das concessionárias. Uma concessionária paulista de 118 km opera com fibra óptica em toda a extensão, WiFi distribuído, estações meteorológicas e mais de 1.400 câmeras, tudo alimentando o CCO, que monitora a rodovia em tempo real e compartilha informações com os órgãos reguladores **[28]**.

#### 3.1.2 Os equipamentos no escopo, e como eles contribuem para a segurança e a continuidade

> **Primeira pergunta obrigatória da Frente 1.**

##### HS WIM · pesagem em movimento

**O que faz.** Sensores de quartzo embutidos no asfalto pesam os caminhões em velocidade de cruzeiro, eixo por eixo, sem que o veículo precise parar. O peso bruto é a soma dos eixos. O sistema faz triagem: **só o veículo identificado com sobrepeso é chamado ao posto fiscal** **[26]**. A tecnologia é recente no Brasil e tem aval regulatório: em agosto de 2024 o Inmetro aprovou três modelos de instrumentos de pesagem automáticos de veículos rodoviários em movimento, e descreve a solução como capaz de **pesar 100% dos veículos, 24 horas por dia** **[29]**.

**Como contribui para a segurança.** O excesso de carga muda a física do caminhão. A carga excedente **altera o centro de gravidade, aumenta a distância de frenagem e eleva o risco de acidentes**, incluindo tombamento em curva, e sobrecarrega freios, pneus e suspensão, elevando a probabilidade de falha mecânica **[30]**. O caso mais grave é a descida de serra, onde **o freio falha por calor e não por peça ruim**: o uso prolongado do pedal aquece lona e tambor até o atrito despencar, e a distância de frenagem cresce com o peso porque a energia a dissipar sobe junto **[30]**.

**Ou seja: o WIM funcionando é o que impede que um caminhão em sobrepeso entre numa serra.** Além disso, ele protege o pavimento do desgaste acelerado e sustenta a fiscalização, que tem limite legal definido: a Resolução CONTRAN nº 882/2021 admite tolerância de 5% sobre os limites de PBT e PBTC e de 12,5% sobre o limite de peso por eixo **[31]**.

##### SCA · estação meteorológica

**O que faz.** Estações automatizadas medem temperatura do ar e do pavimento, umidade, vento, chuva, visibilidade e condição da superfície, e alertam o CCO sobre mudanças bruscas de clima **[26]**.

**O que a operação faz com esse dado.** A Resolução ANTT nº 6.000/2022 atribui ao CCO o papel de **receber, analisar e disseminar os informes sobre as condições do tempo para as diversas áreas de operações da rodovia**, e prevê que o sensoriamento meteorológico combine dados de temperatura, precipitação, umidade e visibilidade obtidos pelos equipamentos da rodovia com dados de radar e satélite **[1]**. Na prática, esses dados alimentam as mensagens exibidas nos painéis, o ajuste de limites de velocidade e o posicionamento de equipes em campo antes da condição se agravar.

**E existem limiares numéricos que disparam ação.** O exemplo documentado é **o do Sistema Anchieta-Imigrantes, de uma concessionária específica**: quando a visibilidade cai abaixo de **100 metros**, o CCO aciona a operação comboio, sob coordenação da Polícia Militar Rodoviária, e quando o volume de chuva passa de **100 milímetros**, o CCO **pode** determinar o fechamento da rodovia **[15]**. **Não é regra geral das rodovias brasileiras, e o projeto usa o número como exemplo real de limiar operacional que dispara ação.**

**Como contribui para a segurança.** O argumento aqui não é volume, é gravidade. A neblina é pouca coisa no total de acidentes: segundo a FHWA, **apenas 3% dos acidentes relacionados ao clima ocorrem em neblina** **[23]**. Mas ela é desproporcional na letalidade: condições de baixa visibilidade responderam por **4% dos acidentes ligados ao clima e 13% das mortes resultantes** **[24]**. No Brasil, o dado de acidentes é **público e verificável** na base aberta da PRF **[25]**, embora **o recorte por condição meteorológica não tenha sido reconfirmado nesta revisão**, e por isso nenhum número deste README venha dela.

**Junte as duas coisas e o risco fica claro.** A neblina causa poucos acidentes, mas os acidentes dela matam mais. E a decisão de acionar comboio depende de um número, no exemplo do item anterior: **100 metros de visibilidade** **[15]**. Um sensor com desvio de leitura justamente nessa faixa **faz o CCO tomar a decisão errada na condição em que o erro custa vida.** Ele não precisa parar de funcionar para causar dano. Basta medir errado.

##### SAT · sensoriamento e análise de tráfego

**O que faz.** Sensores e radares coletam **volume, velocidade e classificação** dos veículos da via **[26]**. A tecnologia principal é o laço indutivo instalado no pavimento, às vezes combinado com sensor de eixo ou radar, e o guia da FHWA registra que **a combinação de laços indutivos com sensores de eixo ou placa de assinatura magnética melhora a qualidade da classificação veicular** **[44]**. O sensoriamento de tráfego veicular é um dos sistemas obrigatórios de controle e monitoração **[1]**.

**Como contribui para a segurança e a continuidade.** De forma indireta, mas estrutural. O SAT é a leitura da operação em tempo real: ele é o que permite perceber que **o fluxo caiu de forma anormal num ponto, que é a assinatura de um incidente**, e é o que alimenta o planejamento de capacidade e as decisões de intervenção na via. Diferente do WIM e do SCA, ele não dispara uma ação de segurança por conta própria: **ele é o insumo que faz as outras decisões serem tomadas na hora certa.**

**E aqui a distinção entre errado e ausente é mais cruel do que nos outros.** Se o SAT para, o CCO percebe e vai atrás. Se o SAT passa a contar errado, **o sistema continua entregando um número plausível**, e esse número entra em relatório, em planejamento e em decisão de operação sem levantar suspeita.

##### A rede de comunicação · fornecedor de contexto, não ativo monitorado

Este ativo tem papel diferente dos três acima, e por isso **está fora da Opção A e fora do modelo de saúde**.

**O que faz.** É a camada que leva o dado do campo até o CCO, e a norma exige que isso aconteça em tempo real **[1]**. Nas rodovias brasileiras ela é híbrida: fibra óptica ao longo da concessão, redes sem fio distribuídas e, cada vez mais, rede móvel.

**Por que ela está no projeto.** Porque quase todos os equipamentos dependem dela, e há um efeito específico que atinge um centro de monitoramento: **quando o enlace cai, vários ativos somem ao mesmo tempo sem terem quebrado.** Se o CMA não souber disso, gera alarme falso em massa e manda equipe a campo atrás de equipamento que está perfeito.

**Como ela falha.** Queda de nó por falha de hardware, degradação da qualidade do enlace por sinal baixo ou interferência, com aumento de perda de pacotes e vazão instável, sobrecarga de tráfego e congestionamento de fila **[32]**. Há ainda o rompimento físico de fibra, que levou uma concessionária de Mato Grosso do Sul a substituir fibra por 4G em 630 km, justamente pelo alto índice de manutenção e pelo risco de rompimentos constantes **[33]**.

**E aparece aqui o mesmo obstáculo dos outros três ativos.** Pesquisa sobre detecção de degradação em redes sem fio registra que, pela natureza estocástica dos indicadores de qualidade do enlace, **é difícil distinguir degradação real de variação aleatória normal** **[34]**. É o mesmo problema do WIM com caminhões de pesos diferentes, aparecendo em outro domínio, **e a saída também é a mesma: olhar a tendência sobre volume, não a leitura isolada.**

#### 3.1.3 Quais falhas podem ocorrer nesses equipamentos

> **Segunda pergunta obrigatória, primeira parte.**

Os ativos deste projeto têm uma coisa em comum: **o modo de falha que importa aqui não é a parada.** É a degradação que não acende alarme.

##### Agrupando por tipo de degradação

Levantando os modos de falha dos equipamentos do kickoff, eles se agrupam em **quatro famílias**. Essa separação importa porque **equipamentos da mesma família se medem do mesmo jeito**, e é ela que justifica o escopo escolhido.

| Família | Como degrada | Exemplos no parque |
|---|---|---|
| **Mecânica** | partes móveis travam ou perdem precisão | motores de giro de câmera PTZ, cancela de pedágio |
| **Óptica e eletrônica** | brilho cai, pixel morre, foco desvia | LED de PMV, lente de câmera, OCR de pórtico |
| **Energia** | bateria perde capacidade de carga | Callbox, nobreaks |
| **Metrológica** | **a medida deriva sem o aparelho parar** | **HS WIM, SCA, laço do SAT** |

**Os três ativos deste projeto são da família metrológica.** É a família em que a falha é silenciosa por definição: **o equipamento não para, ele erra.**

##### HS WIM · deriva de calibração

O guia de pesagem em movimento da FHWA registra que o sensor de quartzo praticamente não exige manutenção, mas **precisa ser calibrado a cada 12 a 18 meses para atender à exatidão de sistema Tipo I, justamente por causa da deriva** **[6]**.

E as fontes **divergem** na frequência recomendada: o guia prático do ISWIM indica calibração anual para quartzo e trimestral ou semestral para piezo polímero **[7]**; um artigo de revisão de **2026** cita necessidade de calibração a cada seis meses para quartzo **[8]**; e um estudo de estabilidade **reporta** a recomendação de ao menos anual, que ele atribui a um trabalho anterior, e **ele próprio conclui que um intervalo fixo de 12 meses não se justifica** **[9]**. **Essa última divergência é a mais útil ao argumento, porque vem de dentro da própria literatura.**

**Essa divergência é um achado, não um problema.** Ela mostra que calibrar por calendário é um chute: ninguém sabe com segurança quando o sensor sai de faixa, porque isso depende do tráfego e do pavimento daquele ponto. As mesmas fontes apontam que a precisão do quartzo é afetada pela **irregularidade da pista** **[8]**, e um estudo recente considerou a **profundidade de sulco do pavimento** como fator **[9]**.

##### SCA · deriva, offset e variação entre sensores

Os valores de calibração de estações meteorológicas rodoviárias **mudam com o tempo, por deriva de componente e por desgaste da superfície do sensor**. E pesquisa publicada mostra que **deriva, erro de offset e variação de fabricação fazem sensores iguais darem leituras diferentes nas mesmas condições**. Há também o fator de obra: sensores de pavimento precisam ser remanejados quando a via é recapeada ou reconstruída.

##### SAT · a sensibilidade do laço

**O SAT não falha calado por acaso. Ele tem um modo de falha com nome na literatura.** Os dados de laço indutivo sofrem de **não detecções** e de **ocupação errada**, como resultado de **ajustes incorretos de nível de sensibilidade nas placas de laço** **[17a]**. E o laço **é propenso a contagens erradas mesmo quando está corretamente instalado e ajustado** **[19]**.

**O que cada lado do defeito faz:**

| Sensibilidade **alta demais** | detecta o veículo cedo e solta tarde · **conta demais** e superestima ocupação |
| Sensibilidade **baixa demais** | **perde veículo pequeno inteiro** · moto, carro baixo |

**E é por isso que o SAT é o mais traiçoeiro dos três.** Um estudo de avaliação veículo a veículo encontrou que, em **dois dos cinco sensores testados**, os erros de contagem a mais **praticamente equilibraram** os de contagem a menos, e que a agregação permite que erros de omissão cancelem erros de comissão **[18]**.

**Atenção ao escopo desse achado:** é observação sobre sensores específicos, **não lei geral**. Não se pode afirmar que os erros sempre se cancelam. **O que se pode afirmar é que a compensação parcial pode acontecer**, e quando acontece o total do dia fecha com o sensor errando o tempo todo.

#### 3.1.4 Quais informações permitem identificar os problemas

> **Segunda pergunta obrigatória, segunda parte.** Esta é a pergunta central da Frente 1: **se o equipamento não para e não alarma, que dado denuncia que ele está errando?**

##### A separação que organiza tudo: dado da operação e dado de si mesmo

Todo equipamento do parque gera **dois tipos de dado**:

| Tipo | O que é | Para que serve |
|---|---|---|
| **Dado da operação** | o que o equipamento mede do mundo: peso, temperatura, contagem de veículos | serve à **operação** da rodovia |
| **Dado de si mesmo** | status, temperatura interna, tensão, erro de comunicação, valores de calibração, horas ligado | serve à **manutenção** |

**Essa distinção é a base do cadastro do CMA.** Mas há um terceiro caminho, e é o mais importante para a família metrológica: **o dado da operação, olhado em volume e ao longo do tempo, também denuncia o sensor.** É esse caminho que o projeto usa.

##### HS WIM · o eixo que não muda de peso

O desafio prático é que caminhões não têm o mesmo peso, então **comparar a média bruta de hoje com a de ontem não distingue sensor derivado de mudança de carga.** A literatura resolve isso com quatro ideias combinadas.

**Primeira: olhar uma classe só.** A referência mundial é a Classe 9 da FHWA, o cavalo-mecânico com semirreboque de 5 eixos, porque ela tem distribuição de peso estável e bem compreendida. **No Brasil, a configuração equivalente é o 3S2**, com 5 eixos e PBT de 40 toneladas.

**Segunda: usar o eixo que varia menos.** O eixo direcional carrega cabine, motor e motorista, e **varia muito menos com a carga** que os demais, embora não seja independente dela: o item 4.1 declara o alcance exato dessa afirmação. O guia de monitoramento de tráfego da FHWA registra que **a calibração é baseada no peso do eixo direcional** de um caminhão daquela classe, e descreve auto-calibração ajustando esse peso para **uma faixa de referência**, e não para um valor fixo **[10]**. Relatórios estaduais confirmam a prática: a rotina **monitora a consistência do peso do eixo dianteiro** do veículo-alvo **[11]**.

**Importante não confundir:** o eixo dianteiro **não é usado para estimar o peso dos outros eixos**. Todos os eixos são pesados de verdade. O eixo dianteiro é **referência do sensor**, e o fator de correção encontrado nele se aplica a todas as leituras daquele equipamento.

**Terceira: olhar a forma da distribuição, não só a média.** A distribuição de peso bruto da classe é **bimodal**, com um pico de caminhão vazio e outro de carregado. Os dois picos são âncoras físicas: o do vazio é a tara, o do carregado fica perto do limite legal. **Se os dois picos deslocam juntos, o sensor derivou. Se só a proporção entre eles muda, foi o perfil de carga que mudou.**

**Quarta: comparar contra uma foto tirada após a última calibração.** É o procedimento de **conjunto de dados de comparação**: montar a amostra de referência imediatamente após a última calibração bem-sucedida e comparar o presente contra ela. **É daqui que sai a decisão de projeto mais importante do CMA**, descrita no item 4.2.

##### SCA · comparação entre sensores e com fonte externa

As fontes apontam dois caminhos, e o CMA usa os dois.

**A comparação interna**, entre variáveis da mesma estação e entre estações vizinhas, porque sensores de pavimento podem divergir em vários graus por diferenças de transferência de calor, o que significa que **comparar dois sensores entre si revela deriva**.

**E a referência externa independente.** A própria norma prevê que o sensoriamento meteorológico combine os dados dos equipamentos da rodovia com **dados de radar e satélite** **[1]**, o que dá ao CMA uma fonte independente para confrontar a leitura local. O projeto usa a **rede pública do INMET**, que administra **mais de 700 estações** no território nacional, com as automáticas captando de hora em hora e os dados acessíveis **gratuitamente e em tempo real** **[13]**. **Com uma ressalva que o próprio INMET publica: o dado das automáticas é bruto e não passa por consistência** **[13]**, e por isso a comparação do CMA usa mais de uma estação de referência.

**Por que a referência externa é indispensável:** se as estações do corredor derivarem juntas, mesmo lote, mesma idade, mesmo contrato de manutenção, **a comparação entre elas não vê nada.**

##### SAT · a mediana do tempo de ocupação

No laço, a indutância é um parâmetro mensurável com faixa de referência, e o indicador clássico de degradação é o **aumento da taxa de falsos positivos e falsos negativos**.

**Mas existe indicador melhor, e é publicado.** A literatura apresenta um algoritmo para avaliar **quão bem a sensibilidade de um laço está ajustada calculando a mediana diária do tempo de ocupação** reportado pelo próprio sensor **[17]**. **É o dado da operação denunciando o sensor**, e é exatamente o terceiro caminho descrito no começo desta seção.

E, como o mesmo ponto costuma ter mais de uma tecnologia medindo a mesma coisa, **a divergência entre elas é por si um sinal.**

#### 3.1.5 Quais impactos uma indisponibilidade pode provocar

> **Segunda pergunta obrigatória, terceira parte.** O impacto se dá em **quatro camadas**, e elas não têm o mesmo peso.

##### Camada 1 · Segurança de quem trafega

**É a camada que manda, e é ela que define a criticidade no item 6.4.**

Um **WIM** fora de exatidão deixa passar caminhão em sobrepeso, com distância de frenagem maior e risco de perda de freio em descida de serra **[30]**. Um **SCA** com leitura errada faz o CCO **não acionar a operação comboio** quando a visibilidade real já está abaixo de 100 metros **[15]**, exatamente na condição em que a letalidade é **desproporcional ao número de acidentes** **[24]**. Um **SAT** errado esconde a assinatura de um incidente.

##### Camada 2 · Continuidade da operação

A norma coloca a monitoração como função coordenada pelo CCO, que deve **receber, analisar e disseminar informações em tempo real** **[1]**. Equipamento indisponível é **CCO cego naquele ponto**. E, quando a rede cai, o efeito é coletivo: vários ativos somem de uma vez **[32]**.

##### Camada 3 · Obrigação contratual e regulatória

Aqui o impacto é **mensurável em dinheiro**, e a cadeia é objetiva.

Os contratos de concessão estabelecem **Parâmetros de Desempenho**, indicadores definidos no contrato e no Programa de Exploração da Rodovia **[35]**. O não atendimento aciona **dois mecanismos distintos**, e a diferença entre eles importa:

| **Desconto de Reequilíbrio** | percentual deduzido da Tarifa Básica de Pedágio que, formalmente, **não constitui penalidade**, e sim recomposição do equilíbrio econômico-financeiro do contrato **[36]** |
| **Penalidades** | a Resolução ANTT nº 6.053/2024 prevê **multa moratória** para infração relativa a parâmetro de desempenho de manutenção, e multa específica para parâmetro de conservação e de serviço operacional **[37]** |

Há ainda a exigência direta de monitorar os equipamentos: um Programa de Exploração da Rodovia determina que **deve ser monitorado o desempenho dos equipamentos quanto ao nível de disponibilidade e sua utilização** **[38]**.

##### Camada 4 · Validade jurídica do que o equipamento produz

**Esta camada é específica do WIM, e é a mais fácil de passar batida.**

Para instrumentos usados em fiscalização de peso, **é obrigatório o controle metrológico legal do Inmetro**, que consiste em aprovação de modelo, verificações e supervisão metrológica **[3]**. Um equipamento fora de exatidão não deixa de funcionar: **ele continua autuando, com erro maior que o admitido.**

**E aqui o projeto faz uma inferência, que declara como tal.** A fonte sustenta que o controle metrológico é obrigatório e que margem de erro maior aumenta o risco de autuação indevida **[3]**. **Que o auto emitido por instrumento fora de exatidão seja juridicamente contestável é conclusão deste trabalho**, a partir da obrigatoriedade do controle, **e não afirmação da fonte**. É inferência razoável e não é citação.

Ou seja, a indisponibilidade silenciosa do WIM **não gera só perda de arrecadação. Gera risco jurídico sobre o que já foi arrecadado.**

##### A conclusão que amarra a Frente 1

Repare no padrão das quatro camadas. **Em todas elas, o dano maior vem do equipamento que mede errado, não do que para.**

O que para gera um alarme, uma ordem de serviço e um prejuízo delimitado. O que mede errado gera **decisão operacional equivocada, relatório regulatório incorreto e autuação contestável**, e faz isso sem que ninguém perceba, até alguém ir conferir.

**É esse o problema que o CMA ataca.**

#### 3.1.6 Diferenças entre manutenção corretiva, preventiva e preditiva

> **Terceira pergunta obrigatória, primeira parte.**

As definições vêm da **ABNT NBR 5462**, que estabelece a terminologia brasileira de confiabilidade e mantenabilidade.

**Como esta tabela cita a norma, e a ressalva é necessária.** A NBR 5462 é **norma paga, sem cópia oficial aberta**, e o texto literal dos verbetes **não foi conferido em cópia da ABNT nesta pesquisa**. A coluna abaixo traz **paráfrase do sentido de cada verbete, e não transcrição**, e por isso não usa aspas. **Conferir o texto exato antes de citar a norma literalmente numa apresentação continua sendo pendência declarada**, nas fontes 4 e 5.

| Estratégia | O sentido do verbete na NBR 5462, em paráfrase | O gatilho |
|---|---|---|
| **Corretiva** | manutenção efetuada **após a ocorrência de uma pane**, destinada a recolocar o item em condições de executar a função requerida **[4]** | **a falha já aconteceu** |
| **Preventiva** | manutenção efetuada **em intervalos predeterminados, ou de acordo com critérios prescritos**, destinada a reduzir a probabilidade de falha ou a degradação do funcionamento **[4]** | **o calendário** ou o uso acumulado |
| **Preditiva** · na norma, **manutenção controlada por condição** | a norma trata a preditiva sob esse nome, caracterizada pela **aplicação sistemática de técnicas de análise** com **meios de supervisão centralizados ou de amostragem** **[5]** | **a condição medida do item** |

##### A distinção que decide este projeto

**A diferença entre preventiva e preditiva não é o quanto se antecipa, é o que dispara a ação.** Preventiva olha o relógio. **Preditiva olha o equipamento.**

Vida útil, por exemplo, é critério **preventivo**: trocar porque fez dois anos ou rodou tantas horas. Ela pode entrar como variável dentro de um índice, **mas não é o critério de decisão deste projeto.**

##### Onde cada estratégia falha nos ativos deste projeto

**A corretiva não serve**, porque nesses equipamentos a pane não é o desfecho esperado. **O WIM não para, ele pesa errado.** Esperar a pane é esperar um evento que pode nunca vir, enquanto o erro acumula.

**A preventiva não basta, e a prova está nas próprias fontes.** A recomendação de calibração do WIM varia de trimestral a 18 meses dependendo de quem recomenda **[6] [7] [8] [9]**. **Se a frequência correta fosse conhecida, não haveria divergência.** Calibrar por calendário erra nos dois sentidos: ou gasta visita em equipamento que estava bom, ou deixa passar meses de medição inválida.

**A preditiva é a única que encaixa.** E repare no que a própria NBR 5462 descreve ao definir a manutenção controlada por condição: **meios de supervisão centralizados aplicando técnicas de análise de forma sistemática** **[5]**. **É exatamente a descrição de um Centro Inteligente de Monitoramento de Ativos.**

**Ressalva de citação, declarada:** a formulação acima é **paráfrase**, não transcrição. A entrada **[5]** explica por quê: o verbete não foi conferido em cópia oficial da ABNT, apenas em reprodução secundária, **e por isso este README não usa aspas em nenhum trecho da norma.**

#### 3.1.7 Os benefícios de acompanhar continuamente a condição dos ativos

> **Terceira pergunta obrigatória, segunda parte.** E aqui o projeto não defende o acompanhamento contínuo por entusiasmo: ele usa um debate real da engenharia de confiabilidade, **em que os dois lados sustentam a mesma conclusão.**

##### O conceito que define a janela: a curva P-F

Na manutenção centrada em confiabilidade, a curva P-F representa a evolução do ativo **do ponto P, onde a falha potencial se torna detectável, até o ponto F, onde a falha se torna funcional e impacta a operação** **[39]**. O **intervalo P-F é o tempo disponível para intervir de forma planejada antes do dano** **[39]**.

As duas definições: **falha potencial** é o ponto em que ocorre uma mudança detectável indicando que uma falha pode ocorrer; **falha funcional** é a incapacidade de cumprir a função dentro de um padrão aceitável **[39]**.

**A regra prática da RCM é que o intervalo de inspeção deve ser menor que o intervalo P-F** **[39]**. E aqui está o problema dos ativos deste projeto: **ninguém sabe o intervalo P-F de um sensor de quartzo**, e é justamente isso que a divergência de 3.1.3 demonstra.

##### A crítica que a curva recebe, e por que ela joga a favor

**Isso é atual e vale conhecer antes de citar.** A curva P-F é criticada por profissionais da área, e as objeções são sérias: **um único indicador de condição que acompanhe fielmente a curva é raro**, e a própria curva de resistência raramente está disponível, porque o fenômeno costuma ser multidimensional **[40]**. A crítica mais dura vai além: como boa parte das falhas é aleatória, **o monitoramento periódico baseado na curva P-F é uma estratégia falha**, e a saída defendida é o **monitoramento contínuo** **[41]**.

**A crítica não derruba o conceito. Derruba a implementação periódica dele.** O que ela ataca é inspecionar de mês em mês confiando numa curva média. O que ela defende é medir sempre.

E o contraponto técnico fecha o raciocínio na mesma direção: **sistemas de monitoramento contínuo mudam fundamentalmente o jogo** em relação à inspeção por rota, e um erro comum é **definir intervalos de inspeção por conveniência**, em rotas mensais ou checagens trimestrais, **em vez de pelo intervalo P-F real de cada modo de falha** **[42]**.

##### Os quatro benefícios, cada um amarrado numa evidência deste documento

| Benefício | Por que ele existe, com a evidência |
|---|---|
| **Troca o calendário pela condição** | a frequência correta de calibração não é conhecida, e as fontes divergem de trimestral a 18 meses **[6] [7] [8] [9]**. Medir sempre é a única forma de saber **quando** aquele sensor específico saiu de faixa |
| **Detecta a falha que não acende alarme** | nos três ativos a falha é metrológica: o equipamento não para, ele erra. **Inspeção periódica não vê o que acontece entre duas inspeções** |
| **Preenche o intervalo entre verificações oficiais** | existe proposta publicada de combinar três medidas para garantir a confiabilidade da pesagem **no intervalo entre verificações oficiais: checagens contínuas, manutenção e calibração** **[43]**. O CMA é a checagem contínua |
| **Reduz o fator Detecção do risco sem trocar uma peça** | no FMEA, o risco é Severidade × Ocorrência × **Detecção** **[22]**. A degradação metrológica é o pior caso de detecção possível. **O CMA derruba o risco melhorando a detecção**, e isso está detalhado em 6.11 |

**E a norma de gestão de ativos vai no mesmo sentido.** A ISO 55001, citada no próprio material da Motiva, adota **priorização baseada em criticidade, probabilidade e custo de falha** e aponta o **uso intensivo de dados em tempo real para decisões baseadas em condição e desempenho** **[20]**.

**O benefício final, e é a tese do projeto em uma frase:** o acompanhamento contínuo é o que transforma **"calibre a cada 12 meses porque é o que o manual diz"** em **"este sensor, neste km, com esta frota passando, vai cruzar o limite legal em 11 dias"**. A segunda frase é uma decisão. A primeira é um calendário.

#### 3.1.8 Opção A · análise de equipamentos rodoviários

> **Opção de aprofundamento escolhida.** O enunciado pede, para ao menos **três** tipos de equipamento, a descrição da **função**, dos **principais problemas** que podem ocorrer, dos **dados que poderiam ser monitorados** e das **consequências de uma falha**.
>
> As seções anteriores tratam esses temas **por assunto**, atravessando os três ativos. Esta seção os consolida **por equipamento**, que é a forma que a Opção A pede, para que as quatro respostas fiquem lado a lado.
>
> **São três equipamentos: HS WIM, SCA e SAT.** A rede de comunicação está descrita em 3.1.2, mas **fora da Opção A**, porque o projeto a trata como fornecedor de contexto e não como ativo monitorado.

---

##### Equipamento 1 · HS WIM, pesagem em movimento em alta velocidade

**Função.** Pesar caminhões em velocidade de cruzeiro, eixo por eixo, com sensores de quartzo embutidos no asfalto, para fazer **triagem**: só o veículo identificado com sobrepeso é chamado ao posto fiscal **[26]**. Homologado no Brasil e capaz de pesar 100% dos veículos, 24 horas por dia **[29]**.

**Principais problemas que podem ocorrer.** **Deriva de calibração é o modo de falha dominante.** O sensor de quartzo quase não exige manutenção, mas precisa de recalibração a cada 12 a 18 meses justamente por causa da deriva **[6]**. Os fatores que a aceleram são locais: **irregularidade da pista** **[8]** e **profundidade de sulco do pavimento** **[9]**. Há também perda de repetibilidade por assentamento no asfalto, vedação e degradação do pavimento em volta do sensor, que é defeito diferente da deriva e pede outra manutenção.

**Dados que poderiam ser monitorados.** Da operação: peso por eixo, peso bruto total, classificação do veículo. De si mesmo: valores de calibração, status, horas ligado. **E o dado que o CMA usa: o peso médio diário do eixo direcional dos caminhões 3S2**, porque o eixo direcional carrega cabine, motor e motorista e **varia muito menos com a carga** que os demais eixos **[10] [11]**. O item 4.1 declara o alcance exato dessa afirmação. Complementam a leitura a forma bimodal da distribuição de peso bruto, o espalhamento das pesagens do dia e a contagem de veículos da classe filtrada.

**Consequências de uma falha.** **Segurança:** caminhão em sobrepeso passa pela triagem e entra na via com distância de frenagem maior, e na descida de serra o freio falha por calor **[30]**. **Jurídica:** o equipamento fora de exatidão não para, e o controle metrológico legal é obrigatório para instrumento de fiscalização de peso **[3]**. **Que o auto emitido por instrumento fora de exatidão seja contestável é inferência deste trabalho, declarada no item 3.1.5, e não afirmação da fonte.** **Patrimonial:** desgaste acelerado do pavimento. **Operacional:** triagem errada manda caminhão legal ao posto fiscal e congestiona a fiscalização.

---

##### Equipamento 2 · SCA, estação meteorológica

**Função.** Medir temperatura do ar e do pavimento, umidade, vento, chuva, visibilidade e condição da superfície, e **alertar o CCO sobre mudanças bruscas de clima** **[26]**. O CCO recebe, analisa e dissemina esses informes para as áreas de operação, combinando-os com radar e satélite **[1]**.

**Principais problemas que podem ocorrer.** Os valores de calibração **mudam com o tempo**, por deriva de componente e desgaste da superfície do sensor. **Deriva, erro de offset e variação de fabricação fazem sensores iguais darem leituras diferentes nas mesmas condições.** Há o **travamento**, em que o sensor para de variar por lente suja, pluviômetro entupido ou congelamento, e **continua reportando um valor plausível**. A literatura de controle de qualidade da OMM chama isso de **"banda morta" causada por sensor bloqueado** **[45]**. E há o fator de obra: sensores de pavimento precisam ser remanejados quando a via é recapeada.

**Dados que poderiam ser monitorados.** Da operação: temperatura do ar e do pavimento, ponto de orvalho, umidade, pressão, vento, precipitação e visibilidade. De si mesmo: valores de calibração e status. **E os dados que o CMA usa, seguindo as três verificações de consistência da OMM [12]:** a **coerência interna** entre variáveis da mesma estação, porque o ponto de orvalho não pode exceder a temperatura; a **coerência temporal** contra o próprio passado recente, que é o que detecta travamento **[45]**; e a **coerência espacial** contra estações vizinhas e contra a **rede pública do INMET** **[13]**, que é a referência externa independente.

**Consequências de uma falha.** **Segurança, e é a consequência mais grave dos três ativos.** A decisão de acionar a operação comboio depende de um número, e o exemplo documentado é o de uma concessionária: **100 metros de visibilidade** **[15]**. Um sensor com desvio nessa faixa **faz o CCO não acionar o comboio numa condição em que a visibilidade real já exige comboio**, e a baixa visibilidade é a condição em que a letalidade é **desproporcional ao número de acidentes** **[24]**. **Operacional:** fechamento de rodovia indevido, ou ausência de fechamento devido, quando o pluviômetro erra perto dos 100 mm **[15]**. **Regulatória:** informe de tempo incorreto transmitido ao CCO, contra a obrigação da norma **[1]**.

---

##### Equipamento 3 · SAT, sensoriamento e análise de tráfego

**Função.** Coletar **volume, velocidade e classificação** dos veículos da via **[26]**, por laço indutivo no pavimento, às vezes combinado com sensor de eixo ou radar **[44]**. É o insumo que permite perceber queda anormal de fluxo, que é a assinatura de um incidente, e que alimenta planejamento de capacidade e decisões de intervenção.

**Principais problemas que podem ocorrer.** **O modo de falha tem nome na literatura: a sensibilidade da placa de laço.** Os dados de laço sofrem de **não detecções** e de **ocupação errada** por **ajuste incorreto de nível de sensibilidade** **[17a]**, e o laço é propenso a contagens erradas **mesmo corretamente instalado e ajustado** **[19]**. Sensibilidade alta demais conta demais; baixa demais perde veículo pequeno inteiro. Somam-se corte ou dano ao cabo, obra de recapeamento e, nas outras tecnologias do mesmo ativo, perda de calibração da câmera e detecções perdidas no radar.

**Dados que poderiam ser monitorados.** Da operação: contagem por faixa, velocidade, classificação e **tempo de ocupação**. De si mesmo: indutância do laço, que é parâmetro mensurável com faixa de referência, e taxa de falso positivo e falso negativo. **E os dois dados que o CMA usa:** a **proporção de veículos pesados no fluxo**, que é o invariante por ter limite publicado, e a **mediana diária do tempo de ocupação**, que é método publicado para avaliar **quão bem a sensibilidade do laço está ajustada** **[17]** e aponta para qual lado ela escorregou.

**Consequências de uma falha.** **Operacional e de planejamento, sem risco direto de vida**, e é por isso que ele tem a menor consequência dos três no item 6.4. Volume e classificação errados entram em relatório, em planejamento de capacidade e em decisão de intervenção **sem levantar suspeita, porque o número continua plausível**. **E há o agravante da compensação:** quando erros a mais equilibram erros a menos **[18]**, o total do dia fecha certo com o sensor errando o tempo todo, **e o indicador mais olhado é justamente o que menos acusa o problema**. Se o SAT para, o CCO percebe. Se ele conta errado, ninguém percebe.

---

#### 3.1.9 Opção C · análise de cenários operacionais

> **Segunda opção de aprofundamento escolhida.** O enunciado pede **três cenários** representando equipamentos em condições **normal, de atenção e de criticidade**, descrevendo **os dados associados**, os **possíveis riscos** e as **ações de manutenção recomendadas**.
>
> Os três cenários usam os três HS WIM da base simulada, para que a comparação seja entre equipamentos do mesmo tipo, no mesmo corredor, diferindo apenas na condição. **Os limites de 8% e 16% são o EMA de verificação e o limite legal de operação [3]**, e o modelo que produz os números está no item 4.

---

##### Cenário 1 · Condição normal, e o que ele esconde

**Os dados associados.** O **WIM-03**, no trecho de planalto de baixo volume.

| referência congelada **R** | 4,76 t |
| média do dia **M** | 4,875 t |
| **desvio** | **+2,41%**, contra um limite de verificação de 8% |
| índice de saúde | **85,0** · faixa **NORMAL** |
| tendência | **não significativa**, p = 0,967 |
| **índice de repetibilidade** | **4,4** · o espalhamento das pesagens **quase dobrou** |

**Os possíveis riscos.** **Este cenário é o mais instrutivo dos três, porque "normal" não quer dizer "sem risco".** A média está certa e não está indo a lugar nenhum: pelo índice de saúde, o equipamento está bem e não precisa de nada. **Mas o espalhamento das pesagens individuais quase dobrou em relação ao período em que ele foi certificado**, medido em MSE: w = 1,956, que é **1,4 vez em desvio padrão**.

E aí está o risco real: **o CMA usa a média, mas a operação usa a pesagem individual.** Um WIM espalhado **manda caminhão legal ao posto fiscal** e, pior, **deixa passar caminhão em sobrepeso**, porque cada leitura individual pode cair longe do valor verdadeiro em qualquer direção. A média esconde; **cada caminhão sofre.** Em termos de consequência, é o risco de segurança do item 3.1.5 acontecendo num equipamento que o painel mostraria em verde.

**As ações de manutenção recomendadas.** **Inspeção física do sensor e do pavimento**, e não recalibração. **Calibração corrige viés, não corrige espalhamento:** recalibrar um sensor espalhado é ajustar o centro de um alvo borrado. Espalhamento é condição física, ligada a assentamento no asfalto, vedação, umidade e degradação do pavimento em volta do sensor. O ativo vai para a fila com **justificativa obrigatória**, porque o operador precisa entender por que um equipamento em faixa normal está sendo atendido.

---

##### Cenário 2 · Condição de atenção

**Os dados associados.** O **WIM-01**, no trecho de serra.

| referência congelada **R** | 4,92 t |
| média do dia **M** | 5,392 t |
| **desvio** | **+9,58%** · já passou o limite de verificação de 8% |
| índice de saúde | **40,1** · faixa **ATENÇÃO** |
| tendência | **significativa**, +1,596 pontos percentuais por semana, R² = 0,9812 |
| prazo até o limite legal de 16% | **28 dias** |
| **aceleração** | **5,54×** · a taxa está crescendo, então **28 dias é o cenário otimista** |

**Os possíveis riscos.** O equipamento **já está fora da faixa de verificação**, o que significa que ele não passaria numa verificação metrológica hoje, embora continue dentro do limite legal de operação. **A medição ainda vale, mas a margem já foi consumida.**

O risco maior está na combinação de três coisas: **a tendência é estatisticamente certa**, o prazo de 28 dias **cabe dentro da janela de planejamento de manutenção**, e a aceleração diz que o prazo real é menor que o calculado. Enquanto isso, **o equipamento está num trecho de serra**, que é onde o sobrepeso tem a pior consequência física: o freio falha por calor e a distância de frenagem cresce com o peso **[30]**. Cada semana de deriva é mais caminhão em sobrepeso passando pela triagem antes da descida.

**E há o risco jurídico se nada for feito:** quanto mais perto do limite legal, mais exposto fica cada auto emitido por aquele equipamento, porque o controle metrológico é obrigatório **[3]**. **Que esses autos fiquem juridicamente frágeis é a inferência do item 3.1.5, do projeto e não da fonte.**

**As ações de manutenção recomendadas.** **Programar verificação metrológica e recalibração dentro da janela**, com prioridade determinada pela criticidade do trecho e não pelo índice. A deriva é **sistemática**, a média saiu de lugar, e isso é exatamente o que a calibração corrige. O prazo emitido vem marcado como **otimista**, pela aceleração. **Essa marca não muda a posição do ativo na fila**, porque a aceleração não entra na chave, como declarado em 6.12: **ela entra na justificativa, para o operador saber que o prazo mostrado é o melhor caso.** A emissão do prazo só acontece porque **a tendência passou no teste t**: sem o teste, qualquer inclinação viraria alarme.

---

##### Cenário 3 · Condição crítica

**Os dados associados.** O **WIM-02**, no trecho de planalto de alto volume, com 13.104 veículos pesados por dia.

| referência congelada **R** | 5,08 t |
| média do dia **M** | 5,862 t |
| **desvio** | **+15,40%** · contra um limite legal de operação de 16% |
| índice de saúde | **3,8** · faixa **CRÍTICO** |
| tendência | **significativa**, p = 3,5 × 10⁻⁸ |
| prazo até 16% | **11 dias** |
| aceleração | 1,35× |

**Os possíveis riscos.** **Este é o cenário em que o risco deixa de ser potencial.** O equipamento está a 0,6 ponto percentual de produzir medição **legalmente inválida para fiscalização**, e tem 11 dias de prazo. Passando de 16%, ele não deixa de funcionar: **ele passa a autuar em massa fora do controle metrológico obrigatório** **[3]**, e o risco se acumula sobre tudo o que foi autuado enquanto ninguém olhava. **Que esses autos sejam juridicamente contestáveis é a inferência do item 3.1.5, do projeto e não da fonte.**

**O agravante é o volume.** São 13.104 pesados por dia no segmento, o que significa que **a quantidade de decisões de triagem tomadas com erro de 15,4% é a maior do corredor.** A consequência de segurança e a jurídica escalam juntas com o volume.

**E o risco de planejamento:** 11 dias é prazo curto para mobilizar verificação metrológica, que depende de agenda de terceiro. **É o tipo de prazo que se perde por não ter sido visto um mês antes**, e é exatamente o que o monitoramento contínuo de 3.1.7 existe para evitar.

**As ações de manutenção recomendadas.** **Verificação metrológica e recalibração com prioridade**, antes do fim do prazo. O ativo entra na camada ordenada da fila com chave alta, não na camada de bloqueio, **porque ele ainda está dentro do limite legal e a medição dele ainda vale**. Se cruzar 16%, muda de natureza: **sai da fila e vira bloqueio**, porque aí não é mais grau de condição, é estado de invalidez, e a regra está em 6.6.

---

##### O que os três cenários provam juntos

| Cenário | Índice | O que o índice diz | **O que o caso ensina** |
|---|---|---|---|
| **Normal** | 85,0 | está bem | **um indicador só não basta**: a repetibilidade acusou o que a saúde não viu |
| **Atenção** | 40,1 | passou da verificação | **a tendência é o que transforma condição em prazo**, e a aceleração qualifica o prazo |
| **Crítico** | 3,8 | perto do limite legal | **o risco já é presente**, e a consequência escala com o volume do trecho |

**Os três R são diferentes e isso é correto:** cada pórtico está num km com frota própria. **R é fato daquele km, não fato nacional.**

---

### 3.2 Frente 2 · Base técnica e organização dos dados

**Opções declaradas: A e C.**

| **Opção A** · estruturação dos dados | cadastro, histórico e base simulada com 9 ativos · **é o conteúdo de 3.2.1 a 3.2.5** |
| **Opção C** · modelagem de indicadores | **índice de saúde de 0 a 100**, com fórmula e aplicação demonstrada em nove equipamentos · **é o item 4** |

#### 3.2.1 O cadastro se desenha a partir das decisões

> **Primeira pergunta obrigatória:** quais informações devem compor o cadastro e o histórico, incluindo identificação, localização, tipo, condição operacional, ocorrências e criticidade.

Um cadastro de ativos não é uma lista de campos bonitos. Sobre a ISO 55001 a referência é clara: **a norma não prescreve campos, ela prescreve as decisões que o registro precisa sustentar** **[46]**.

Por isso este cadastro foi montado **de trás para frente**: primeiro a decisão que o CMA precisa tomar, depois o dado que ela exige.

| Decisão que o CMA toma | Dado que ela exige |
|---|---|
| que equipamento é este e onde está | identificação, tipo, modelo, data de instalação, localização |
| qual a condição dele agora | medição mais recente, desvio estimado, data da leitura |
| **está piorando, e em que ritmo** | **histórico de medições ao longo do tempo** |
| qual a consequência se ele errar | contexto do local, volume, tipo de trecho, redundância |
| comparado com qual limite | referência metrológica e data da última calibração |
| o que fazer, e por quê | recomendação, regra aplicada e registro da decisão |

**Repare na terceira linha.** Ela é a que obriga o cadastro a se partir em dois, porque **todas as outras têm um valor por ativo e essa tem muitos**.

##### Dois tipos de campo, e a diferença decide o projeto

| **campo registrado** | veio de fora · alguém cadastrou ou o sensor enviou |
| **campo calculado** | saiu de uma regra aplicada sobre os registrados |

**Nenhum campo de diagnóstico é digitado neste projeto.** Condição, criticidade e prioridade são **sempre calculadas**. Se a situação do equipamento for preenchida à mão, **alguém decidiu antes do sistema e o CMA perde a função**. É também o que garante rastreabilidade: todo valor calculado se reproduz a partir dos registrados e da regra.

#### 3.2.2 Os campos

**Registrados**

| Grupo | Campos |
|---|---|
| Identificação | `id`, `tipo`, `modelo`, `fabricante`, `data_instalacao` |
| Localização | `rodovia`, `km`, `sentido`, `segmento` |
| Contexto de risco | `tipo_trecho`, `volume_diario_medio`, `pesados_dia`, `dias_neblina_ano`, `acidentes_trecho_ano`, `tem_redundancia` |
| Referência metrológica | `classe_exatidao`, `limite_referencia`, `limite_externo`, `data_ultima_calibracao`, `valor_referencia`, `mse_referencia` |
| Dependência | `enlace_id` |

**Uma escolha consciente sobre o identificador: o `id` não carrega significado.** Ele não diz o segmento nem o tipo de trecho. **Se o ativo for remanejado, o id continua válido e só os campos de localização mudam.** Etiqueta não substitui atributo.

**Calculados**

| Campo | Vem de |
|---|---|
| `desvio` | invariante do dia comparado com `valor_referencia` |
| `razao` | desvio dividido pelo `limite_referencia` |
| `indice_saude` · `indice_repetibilidade` | fórmulas do item 4 |
| `faixa` | limiares aplicados sobre a razão |
| `tendencia` · `prazo` | inclinação do desvio no histórico e tempo até o limite |
| `criticidade` | consequência do tipo × exposição do trecho |
| `urgencia` | o maior entre urgência presente e futura, item 6.5 |
| `prioridade` | **criticidade × urgência** |
| `data_calculo` | quando o cálculo rodou |

**O histórico é coleção separada**, com um registro por ativo por dia, e os três níveis de dado estão no item 4.8.

##### Um registro simulado, preenchido: o WIM-01

**Lista de campos não é registro.** Abaixo o mesmo WIM-01 do cenário 2 do item 3.1.9 e da demonstração do 4.9, com valor em cada campo. **Os valores são simulados**, e estão aqui também como **prova de consistência**: se qualquer um deles não reproduzisse os números daqueles dois itens, o documento estaria se contradizendo.

**Registrados**

| Campo | Valor | De onde veio |
|---|---|---|
| `id` | `WIM-01` | cadastro · **não carrega significado**, pelo princípio do item 3.2.2 |
| `tipo` | `HS-WIM` | cadastro |
| `modelo` · `fabricante` | sensor piezelétrico de quartzo | cadastro |
| `data_instalacao` | 2023-04-18 | cadastro |
| `rodovia` · `km` · `sentido` | SP-000 · km 42,3 · norte | cadastro |
| `segmento` · `tipo_trecho` | `A` · **serra** | cadastro · o trecho A do item 4.9 |
| `volume_diario_medio` | 18.000 | atributo do trecho A |
| `pesados_dia` | **5.112** | atributo do trecho A · **é este número que gera a exposição** |
| `dias_neblina_ano` | 95 | atributo do trecho A · **não é usado por este ativo**, serve ao SCA-01 do mesmo trecho |
| `acidentes_trecho_ano` | 37 | contexto do trecho · **nenhuma regra atual consome este campo**, e ele está no cadastro por decisão do item 3.2.1 |
| `tem_redundancia` | `false` | cadastro · entra na **confiança**, não na criticidade, pelo item 6.11 |
| `classe_exatidao` | **C** | parâmetro declarado em 4.11 · a mais permissiva das três |
| `limite_referencia` | **8%** | da classe C, item 4.4 |
| `limite_externo` | **16%** | da classe C, item 4.4 |
| `data_ultima_calibracao` | 2025-12-05 | cadastro · **é ela que define a janela de referência** |
| `valor_referencia` | **4,92 t** | **medido pelo próprio equipamento** nos 30 dias após essa calibração, e congelado · item 4.2 |
| `mse_referencia` | 0,0180 t² | medido na mesma janela e congelado |
| `enlace_id` | `ENL-A2` | cadastro · é por ele que o CMA distingue sensor quebrado de enlace caído |

**Calculados**

**Nenhum destes é digitado.** Cada linha mostra a conta, e todos os valores batem com o 3.1.9 e o 4.9.

| Campo | Valor | A conta |
|---|---|---|
| `M` do dia | 5,392 t | média das pesagens de eixo direcional de 3S2 do dia · fórmula 1 |
| `n_medicoes` | 88 | passa do mínimo de 25% da mediana do trecho · item 4.11 |
| `desvio` | **+9,58%** | ( 5,392 − 4,92 ) ÷ 4,92 × 100 · fórmula 3 |
| `razao` · z | **1,198** | 9,58 ÷ 8 · fórmula 5 |
| `indice_saude` | **40,1** | 100 × ( 1 − 1,198 ÷ 2 ) · fórmula 6 |
| `mse_dia` | 0,0177 t² | espalhamento das pesagens do dia |
| `indice_repetibilidade` | **100,0** | w = 0,0177 ÷ 0,0180 = 0,983 · IR = 100 × ( 2 − 0,983 ) = 101,7, **travado no teto** |
| `faixa` | **ATENÇÃO** | 1 < 1,198 ≤ 1,5 · item 4.5 |
| `tendencia` | **significativa** · 𝛽̂₁ = 0,228 p.p./dia · R² = 0,9812 | os mesmos 1,596 p.p. por semana do 3.1.9, na unidade da fórmula · item 4.7 |
| `prazo` | **28 dias** | ( 16 − 9,58 ) ÷ 0,228 · fórmula 10b |
| `aceleracao` | **5,54×** | 𝛽̂₁ da janela atual ÷ 𝛽̂₁ da anterior · prazo marcado como **otimista** |
| `criticidade` | **4** | consequência 2 do WIM × exposição 2, porque 5.112 pesados está entre 2.000 e 10.000 · item 6.4 |
| `urgencia` | **0,599** | presente = ( 100 − 40,1 ) ÷ 100 = 0,599 · futura = 1 − 28 ÷ 30 = 0,067 · **vence a maior** |
| `prioridade` | **2,40** | 4 × 0,599 · é a **4ª posição** da fila do item 6.7 |
| `data_calculo` | 2026-11-29 | quando o cálculo rodou |

**Dois registros do histórico, que é coleção separada**

| `id` | `data` | `M` | `n_medicoes` | `mse_dia` |
|---|---|---|---|---|
| `WIM-01` | 2026-11-28 | 5,390 t | 91 | 0,0179 t² |
| `WIM-01` | 2026-11-29 | 5,392 t | 88 | 0,0177 t² |

**São exatamente os três campos que o item 4.8 define como agregado diário:** invariante, contagem e espalhamento. **E o critério de o que entra aqui é um só, e dá para testar campo a campo:**

> **O histórico guarda apenas o que foi medido naquele dia e não depende de nada de fora do dia.**

**Aplique o teste e veja o que ele barra.** O `desvio` reprova, porque precisa do `valor_referencia`, que está no cadastro. O `indice_saude` reprova, porque precisa do `limite_referencia`, que vem da norma. A `faixa`, a `criticidade` e a `prioridade` reprovam pelo mesmo motivo. **Nenhum deles é do dia: todos são do dia mais alguma coisa.**

**Por que isso não é purismo.** Guardar resultado de regra amarraria o passado a uma versão da regra. Se uma portaria nova mudar o EMA, **o índice guardado fica velho e a série histórica passa a misturar duas réguas.** Com o histórico guardando só a medição, o recálculo alcança o passado inteiro e a comparação continua válida. **É o que o quarto evento do item 3.2.6 depende para funcionar**, e é por isso que o critério acima vale mais que uma lista de campos proibidos.

#### 3.2.3 As estruturas de dados

> **Segunda pergunta obrigatória:** como os registros podem ser organizados e consultados utilizando estruturas de dados, algoritmos de busca e ordenação.

**Cada estrutura foi escolhida pela operação que ela precisa servir**, e não pelo tipo de dado isolado.

| Estrutura | Guarda | Por que esta e não outra |
|---|---|---|
| **lista de dicionários** | o cadastro dos 9 ativos | os campos têm **nome** e **tipos diferentes** no mesmo registro, o que pede dicionário. A lista envolve a coleção e permite **percorrer e ordenar**, que é o que a fila exige. **Nove dicionários em variáveis separadas não podem ser percorridos nem ordenados** |
| **lista de tuplas** | o histórico diário de cada ativo | cada registro diário é **fechado depois de gravado**: o dia 12 de março sempre vai dizer o que disse. **A tupla é imutável e expressa isso.** A lista é o container que cresce e preserva a ordem temporal de que a tendência precisa |
| **matriz** | a distribuição de medições por faixa ao longo do tempo | o dado é **só número** e tem **duas dimensões ao mesmo tempo**: a faixa nas linhas, o período nas colunas. É o que permite comparar **a forma da distribuição**, e não apenas a média |
| **dicionário simples** | os parâmetros do modelo | acesso direto pelo nome, sem varrer coleção. **Manter os parâmetros fora do código é o que permite recalibrar o modelo sem reescrever a lógica**, e é o que torna o EMA um dado de cadastro em vez de constante |

##### Como o cadastro acha o histórico

As duas coleções são separadas e ligadas pelo **`id` do ativo**. Consultar o histórico de um ativo é **filtrar a coleção por esse id**.

**É o mesmo conceito de chave estrangeira**, e **não exige banco de dados nem SQL**. A separação é deliberada: **o cadastro é pequeno e estável, o histórico é grande e cresce todo dia.**

#### 3.2.4 Busca e ordenação

**Busca e consulta**

| Consulta | Abordagem | Custo |
|---|---|---|
| dados de um ativo pelo `id` | **busca sequencial** na lista | com 9 registros é irrelevante · **para centenas, o caminho é indexar por `id` num dicionário**, que dá acesso direto sem varrer |
| todos os ativos de um tipo ou segmento | **filtro** por campo | percorre a coleção uma vez |
| histórico de um ativo num período | **filtro em duas condições**: o `id` e a janela de datas | percorre o histórico uma vez |
| ativos que dependem de um enlace | **filtro** por `enlace_id` | percorre a coleção uma vez |

**A última parece miúda e é das mais importantes: é ela que permite ao CMA perceber que vários ativos silenciaram juntos porque o enlace caiu, e não porque quebraram.**

**Ordenação**

A ordenação tem um uso central: **montar a fila de atendimento**. Os ativos são ordenados pela **chave de prioridade**, do mais urgente para o menos.

**Não é pelo índice de saúde puro**, e o item 6.1 mostra por que confundir os dois quebra o sistema.

**Duas consequências de projeto:** a chave de ordenação é **calculada, nunca digitada**, o que mantém a fila auditável e permite reproduzir por que um ativo está à frente de outro; e **empate precisa de critério**, declarado no item 6.7.

#### 3.2.5 Algoritmos, condicionais, repetições e funções

> **Terceira pergunta obrigatória:** como algoritmos, estruturas condicionais, repetições e funções podem ser utilizados para analisar registros, identificar situações de atenção e produzir indicadores.

**Repetições**

| percorrer as medições do dia para **somar e contar**, produzindo média e espalhamento |
| percorrer o histórico **em ordem de data** para calcular a tendência |
| percorrer a coleção de ativos para aplicar o cálculo a **todos**, sem escrever o nome de cada um |

**Condicionais**

| comparar a razão com os limiares para **classificar a faixa** entre as quatro do item 4.5 |
| **verificar se o dia tem medições suficientes** antes de usá-lo · abaixo do mínimo ele vira "dado insuficiente" e não entra na tendência |
| **antes de alarmar um ativo, verificar o estado do enlace dele** · se o enlace está degradado, o silêncio é explicado pela rede e não gera ordem de serviço |
| **emitir previsão de prazo apenas se a tendência passa no teste t** |

**As três últimas são as que evitam alarme falso**, e são resposta direta ao problema que a Motiva descreveu.

**Funções**

| Função | Entrada | Saída |
|---|---|---|
| calcular o invariante do dia | medições do dia | média ou mediana, e espalhamento |
| estimar desvio | invariante do dia, valor de referência | desvio |
| normalizar | desvio, limite de referência | **razão adimensional z** |
| calcular índice de saúde | razão | número de 0 a 100 |
| calcular índice de repetibilidade | espalhamento do dia e o de referência | número de 0 a 100 |
| classificar faixa | razão, limiares | normal, atenção, crítico ou fora do limite |
| calcular tendência | histórico de um ativo | inclinação e significância |
| estimar prazo | desvio, inclinação, limite externo | dias |
| calcular criticidade | tipo do ativo, contexto do trecho | consequência × exposição |
| calcular urgência | índices, prazo, horizonte | número de 0 a 1 |
| priorizar | criticidade, urgência | chave de ordenação |

**A separação em funções é o que torna o modelo defensável.** Se um dia o EMA mudar por nova portaria, ou um limiar for recalibrado, **muda-se uma função ou um parâmetro, e não o sistema todo.**

#### 3.2.6 Como os dados são atualizados

> **A segunda metade da pergunta da Opção A.** A consulta está em 3.2.4; aqui está a atualização.

**Atualizar neste projeto nunca é escrever um diagnóstico.** O princípio do item 3.2.1 vale aqui inteiro: **campo calculado não se escreve, se recalcula.** Então toda atualização é a escrita de um campo registrado, seguida da regra rodando de novo.

**São quatro eventos, e só quatro.**

| Evento | O que é escrito | O que é recalculado | O que não se mexe |
|---|---|---|---|
| **chega um dia novo** | um registro novo no histórico: `M`, `n_medicoes`, `mse_dia` | desvio, z, os dois índices, faixa, tendência, prazo, aceleração, urgência e prioridade | o cadastro e as referências congeladas |
| **o ativo é recalibrado** | `data_ultima_calibracao` | **tudo**, depois que a nova janela de referência fechar | o histórico anterior, que **não se apaga** |
| **muda o cadastro** · remanejamento, obra, mudança de frota no trecho | o campo de localização ou de contexto que mudou | **criticidade e prioridade**, porque a exposição mudou | os índices e o histórico, que não dependem do trecho |
| **muda a regra** · nova portaria, limiar recalibrado | o parâmetro, em um lugar só | tudo o que depende dele, **sobre o histórico que já existe** | os dados medidos |

**O segundo evento é o único que quebra uma referência de propósito, e ele merece a regra escrita.**

A recalibração **invalida o `valor_referencia` e o `mse_referencia` anteriores**, porque eles descreviam um equipamento que não existe mais: o erro sistemático que eles carregavam acabou de ser corrigido. **Mas a nova referência não nasce pronta.** Ela é a média dos **30 dias seguintes**, pelo item 4.2, e durante esses 30 dias o ativo **não tem índice de saúde**.

**E isso é regra, não falha:** um equipamento recém-calibrado é o que há de mais confiável no corredor, e o CMA **não precisa de índice para saber disso**. No painel ele aparece como **em formação de referência**, com a data em que a janela fecha. O mesmo vale para a tendência, que só volta a ser testada quando houver 30 dias da nova janela.

**O que o terceiro evento revela sobre o desenho.** Remanejar um ativo muda a criticidade dele sem tocar em nenhuma medição, e isso só funciona porque o `id` **não carrega significado**, como o item 3.2.2 declarou. **Se o id tivesse o segmento dentro, remanejar exigiria trocar a chave e reescrever o histórico inteiro.**

**E o quarto é o que o item 3.2.5 preparou.** Parâmetro mora em um lugar só, então mudança de norma é **uma linha**, e o recálculo roda sobre o histórico guardado. **É por isso que o histórico não guarda faixa nem prioridade:** se guardasse, a nova regra não alcançaria o passado, e comparar antes e depois viraria comparação entre duas réguas.

### 3.3 Frente 3 · Arquitetura e inteligência de decisão

**Opções declaradas: A, B e C.**

| **Opção A** · regras de diagnóstico e priorização | as duas camadas da fila, a chave de prioridade e as ações recomendadas · **item 6** |
| **Opção B** · análise de tendências e previsão | regressão linear simples sobre o desvio, com 𝛽̂₁, R², teste t de significância e previsão por expansão de Taylor · **itens 4.7 e 6.5**, com os dados de exemplo em 3.1.9 e 4.9 |
| **Opção C** · arquitetura da solução | diagrama de componentes e fluxo de informação · **item 5** |

---

## 4. Dados e indicadores para acompanhar a condição dos equipamentos

> **Este é o resultado da Opção C da Frente 2.** A Opção A da mesma frente, com o cadastro, as estruturas de dados, a busca e a ordenação, está no item 3.2.

### 4.1 O princípio: o invariante

O CMA não monitora "a medição". Monitora o **invariante**: uma grandeza que, **se o equipamento estivesse perfeito, não deveria mudar**.

| Ativo | Invariante | Por que ele não deveria mudar |
|---|---|---|
| **HS WIM** | **peso médio diário do eixo direcional dos caminhões 3S2** | o eixo direcional carrega cabine, motor e motorista, e **varia muito menos com a carga** que os demais **[10] [11]** |
| **SCA** | **diferença entre a temperatura local e a de referências próximas**, incluindo a rede pública do INMET **[13]** | a diferença entre dois pontos tem **média estável**, porque a altitude não muda |
| **SAT** | **proporção de veículos pesados no fluxo**, comparada contra o mesmo dia da semana | a composição do tráfego num mesmo km depende da economia da região, não do dia |

#### O alcance exato de cada um, declarado

**Nenhum dos três é invariante no sentido estrito, e o projeto não afirma isso.** O que o modelo exige é que **o valor esperado da média diária seja estável** enquanto o equipamento estiver correto. Isso é mais fraco que "não muda", e é o suficiente.

| **HS WIM** | o eixo direcional **recebe parte da carga do semirreboque pelo pino-rei**, então ele varia caminhão a caminhão. A fonte 10 mostra isso: a auto-calibração ajusta esse peso para uma **faixa**, e não para um valor fixo **[10]**. **O que estabiliza é a média sobre centenas de 3S2 por dia**, e a largura dessa faixa é a medida do piso de detecção do método |
| **SCA** | a diferença de temperatura entre duas estações **não é constante instante a instante**: inversão térmica, vento e nuvem mudam o gradiente, ainda mais em serra. **A variação natural diária dessa diferença é maior que o limite usado**, e é por isso que a comparação roda sobre a **média do dia e sob condição filtrada**, nunca sobre a leitura isolada |
| **SAT** | a proporção de pesados tem **ciclo semanal forte**: cai no fim de semana e em feriado, e muda em safra. **Por isso a comparação é contra o mesmo dia da semana**, e não contra a referência corrida |

**E isso muda a fórmula 2 no SAT, o que precisa estar escrito.** Nos outros dois ativos o **R é um valor único**, a média do invariante nos 30 dias após a calibração. **No SAT são sete valores de R, um por dia da semana**, e a terça-feira de hoje é comparada contra a média das terças da janela de referência.

**Limitação declarada, e é séria:** uma janela de 30 dias tem **cerca de quatro amostras por dia da semana**. Quatro amostras produzem uma referência frágil, e é por isso que o item 9.1 coloca a janela de referência do SAT entre os parâmetros a calibrar contra histórico real. **A alternativa, usar R corrido, trocaria uma referência frágil por um confundidor garantido.**

**Essas três ressalvas limitam o que o CMA detecta**, e estão repetidas nas limitações do item 4.12.

**Por que isso resolve o problema central.** Comparar grandezas diferentes é impossível: não se compara tonelada com grau Celsius. Mas comparar **o quanto cada invariante se afastou da própria referência, dividido pelo limite daquele ativo**, produz um número **adimensional**. É isso que permite uma escala única para equipamentos que medem coisas diferentes.

### 4.2 A referência é medida, não consultada

**O valor de referência R de cada equipamento é a média do invariante nos 30 dias seguintes à calibração aprovada, e fica congelado.**

**Uma diferença que vale para o SAT, e está na fórmula 2.** No WIM e no SCA o R é **um valor único**. No SAT são **sete valores, um por dia da semana**, pelo ciclo semanal declarado no item 4.1, e a terça de hoje é comparada contra a média das terças da janela de referência.

**Por que é legítimo:** foi produzido por um instrumento que a autoridade metrológica acabara de certificar. Se ele estava correto e mediu aquela média, aquela média **é** o valor correto daquele km.

**Por que não vem de tabela:** porque não existe. Não há média brasileira publicada de peso real de eixo dianteiro por classe. E mesmo que houvesse, não serviria: **cada trecho tem uma frota diferente passando.**

**Por que é congelado e não móvel:** existem sistemas de WIM que se autocalibram contra média móvel. Nesses, **a deriva é absorvida pelo ajuste e desaparece**. Se R acompanhasse o sensor, o CMA não teria o que detectar.

### 4.3 A cadeia de cálculo, em quatro passos

| Passo | Fórmula | O que responde |
|---|---|---|
| **1** | **M** = média (ou mediana) das medições do dia | qual o invariante hoje |
| **2** | **desvio** = M − R, relativo ou absoluto conforme o ativo | quanto se afastou de si mesmo |
| **3** | **z** = \| desvio \| ÷ limite de referência | **esse desvio é muito ou pouco para este equipamento** |
| **4** | **S = 100 × ( 1 − z ÷ 2 )**, travado em [0, 100] | a condição numa escala comparável |

**O z é a peça central.** Ele é adimensional, e é o que permite ler os três ativos na mesma escala sem saber qual era a unidade original.

**O índice tem três pontos de ancoragem.** O z = 1 é o limite de referência e o z = 2 é o limite externo, **ambos publicados no WIM e no SCA**. No SAT só o externo é publicado, e o de referência é construção declarada, como a seção seguinte explica:

| z = 0 | sem desvio | **S = 100** |
| z = 1 | **no limite de referência** | **S = 50** |
| z = 2 | **no limite externo** | **S = 0** |

**O 50 não foi escolhido em dois dos três ativos, e foi construído no terceiro.** Vale separar, porque é diferença real:

| **HS WIM** | **8% e 16% são os dois publicados** · a razão 2 **sai da norma**, e o 50 cai no meio sozinho |
| **SCA** | **0,1 K e 0,2 K são os dois publicados** · mesma coisa |
| **SAT** | **só o 10% é publicado.** Os 5% são escolha nossa, metade dele, **e é essa escolha que cria a razão 2** |

**Então no SAT o argumento é circular, e o projeto declara isso em vez de esconder.** Escolhemos a metade **porque** queríamos que o zero do índice caísse na fronteira da aceitabilidade publicada, e a razão 2 veio junto. **Nos outros dois a razão é fato da norma; no SAT ela é consequência da nossa escolha.** O item 4.4 explica por que a metade é mais defensável que o dobro.

### 4.4 De onde vem o limite de cada ativo

**Nenhum destes números foi inventado, mas eles não têm todos a mesma procedência**, e a diferença precisa ficar à vista:

| **cinco dos seis** | 8% e 16% no WIM, 0,1 K e 0,2 K no SCA, 10% no SAT · **saem direto de documento publicado** |
| **um** | os **5% do SAT** · **não aparecem em documento nenhum**: são metade do limite publicado, por escolha declarada do projeto |

**E há uma segunda coisa a declarar, que vale para os seis:** o projeto aplica esses números a **uma estatística derivada** da grandeza que eles governam. A seção "As três transposições", logo abaixo, trata disso.

| Ativo | z = 1 | z = 2 | Fonte | Natureza |
|---|---|---|---|---|
| **HS WIM** | **8%** | **16%** | EMA de verificação e de supervisão, **classe de exatidão C** **[3]** | **norma metrológica brasileira** · aprovado ou reprovado |
| **SCA** | **0,1 K** | **0,2 K** | incerteza requerida e alcançável da OMM **[12]** | norma técnica internacional · **escala de significância** |
| **SAT** | **5%** | **10%** | tolerância de classificação da FHWA **[16]** | guia técnico · escala de significância |

**Uma distinção que o README precisa fazer e faz:** no WIM, passar de 16% torna a medição **inválida para fiscalização**. No SCA e no SAT, passar do limite externo **não torna nada ilegal**: a OMM e a FHWA dizem o que é bom, não o que é obrigatório. **O projeto não equipara norma metrológica com recomendação técnica.**

#### A classe de exatidão do WIM, declarada

A regulamentação não tem **um** par de números, tem um par **por classe de exatidão** **[3]**. Para verificação os erros são **4%, 6% e 8%**, e para supervisão metrológica **8%, 12% e 16%**, conforme a classe **A, B ou C**.

**Este projeto adota a classe C**, que é a mais permissiva, e isso é escolha declarada. **Um equipamento homologado em classe A teria todos os limites pela metade**, e a mesma fórmula produziria índices muito menores para o mesmo desvio. Na implementação, o limite deve vir da **classe homologada de cada equipamento**, lida do cadastro, e não ficar fixo no código.

**Repare que o fator 2 entre verificação e supervisão vale dentro de cada classe:** 4 e 8 na A, 6 e 12 na B, 8 e 16 na C. **É isso que sustenta a ancoragem do índice, e não o par específico que a demonstração usa.**

#### As três transposições, declaradas

**Esta é a ressalva mais importante do modelo inteiro, e ela vale para os três ativos.** Em todos, o número publicado governa **uma grandeza** e o CMA aplica ele a **uma estatística derivada dessa grandeza**. Não é leitura literal da norma, é construção do projeto:

| **HS WIM** | o EMA governa **cada pesagem de eixo contra a carga estática**. O CMA aplica ao **viés da média diária**. A consequência é concreta: com viés de 15% na média, **uma parte das pesagens individuais já passou de 16%**, então o equipamento sai de validade **antes** de o índice chegar a zero. **A transposição é otimista, e o índice de repetibilidade do item 4.6 existe em parte para cobrir esse flanco** |
| **SAT** | a tolerância da FHWA é **regra de controle de qualidade de contagem contra contagem de referência** **[16]**. O CMA aplica à **variação da proporção de classes**. São coisas diferentes, e o que a transposição preserva é a ordem de grandeza do que a FHWA considera aceitável |
| **SCA** | os valores da OMM são **incertezas de medição de uma estação** **[12]**, não limites para a diferença entre duas. E há um efeito perverso: usando a incerteza alcançável como zero do índice, **uma estação com desempenho de estado da arte tiraria nota baixa**. A transposição é a mais frágil das três |

**Por que mesmo assim o projeto usa esses números.** Porque a alternativa é inventar limiar, e **limiar inventado não se discute, limiar transposto se discute.** Um avaliador pode discordar da transposição, e vai discordar **de uma escolha declarada, com a grandeza original nomeada ao lado**. Calibrar esses três limites contra variabilidade observada é item da Sprint 2, no item 9.1.

**E no SAT o segundo limiar é convenção declarada:** a FHWA publica **um** limite por tipo de medição, não dois níveis **[16]**. Os 5% são **metade do publicado**, escolhidos para que **o zero do modelo caia exatamente na fronteira da aceitabilidade**, e porque subdividir para dentro de um limite conhecido é mais defensável que extrapolar para fora dele.

### 4.5 As quatro faixas

| Faixa | z | S | O que significa | Ação |
|---|---|---|---|---|
| **Normal** | z ≤ 1 | 100 a 50 | dentro do limite de referência | monitorar |
| **Atenção** | 1 < z ≤ 1,5 | 50 a 25 | passou do limite de referência | validar tendência e prazo |
| **Crítico** | 1,5 < z ≤ 2 | 25 a 0 | aproximando-se do limite externo | **correr antes de sair do limite** |
| **Inválido** / fora de especificação | z > 2 | 0 | fora do limite externo | **depende do ativo: ver abaixo** |

**Dois dos três cortes vêm da norma e o terceiro é construção declarada:** o limite de referência (z = 1) e o limite externo (z = 2) são os valores publicados; **o corte do meio (z = 1,5) é a média aritmética entre eles**, escolhida por este projeto e listada entre os parâmetros declarados do item 4.11. No WIM isso dá 8%, 12% e 16%, sendo o **12% a média dos dois valores publicados, e não um terceiro valor da norma**.

**A desigualdade é "menor ou igual", e isso vem da definição de EMA:** o Inmetro define erro máximo admissível como o valor extremo do erro **admitido** por especificações ou regulamentos **[2]**. **Erro igual ao limite ainda é admitido; só acima dele está fora.** A mesma fonte registra que **"tolerância" não deve ser usado para designar EMA** **[2]**, e é por isso que este projeto escreve EMA em todo lugar.

**A quarta faixa é o estado que a operação existe para nunca alcançar.** Por isso ela se chama **inválido**, e não crítico: crítico é a faixa onde ainda há o que fazer.

**E a ação da quarta faixa não é a mesma nos três ativos.** A diferença de natureza da tabela acima gera uma diferença de conduta, e ela precisa estar escrita:

| **HS WIM** | **inválido** · a medição não serve para fiscalizar, então o equipamento **sai de operação para fiscalização** e vira bloqueio no item 6.6 |
| **SCA e SAT** | **fora de especificação** · o dado deixa de ser confiável, mas **a operação continua com alerta** |

**Por que a diferença, e ela é deliberada.** Desligar uma estação meteorológica que aciona comboio em neblina é **pior** do que operar com ela enviesada: tira a informação inteira em vez de degradá-la. O mesmo vale para a contagem do SAT. **No WIM não há essa escolha, porque o que a lei invalida não é o equipamento, é o auto de infração.**

**Nenhum dos nove ativos simulados está na quarta faixa, e isso é proposital:** a demonstração cobre os três cenários que o enunciado pede, e o quarto estado é documentado pela regra, não pelo exemplo.

### 4.6 O segundo indicador: repetibilidade

**Existe um modo de falha que o índice de saúde não vê.** Dois dias podem ter a mesma média e serem muito diferentes:

| Dia A | 4,8 · 4,9 · 5,0 · 5,1 · 5,2 | média **5,00** | MSE **0,020** | desvio padrão **0,141** |
| Dia B | 3,5 · 4,2 · 5,0 · 5,8 · 6,5 | média **5,00** | MSE **1,156** | desvio padrão **1,075** |

**Média idêntica, e o MSE do dia B é 58 vezes maior.** Em desvio padrão isso é **7,6 vezes**, porque o MSE é quadrático. O índice de saúde daria o mesmo número nos dois, e o dia B é um sensor em que não se confia.

> **w** = MSE de hoje ÷ MSE da referência · **IR = 100 × ( 2 − w )**, travado em [0, 100]

**A escala do IR é o MSE, não o desvio padrão, e isso muda como o número se lê.** O ponto zero em w = 2 é **o dobro do MSE**, que corresponde a **1,41 vez o desvio padrão**. Toda vez que este documento fala em "espalhamento dobrou", está falando de MSE.

**E o IR não tem a mesma ancoragem do índice de saúde.** No índice de saúde, a referência cai em 50. **No IR, a referência cai em 100**, e qualquer dia com dispersão igual ou menor que a de referência também dá 100, porque a conta trava no teto. **São duas escalas diferentes, e o IR é unilateral de propósito:** ele só precisa responder "o espalhamento cresceu, e quanto". Dispersão **caindo** não é melhoria, é o travamento do item 4.10, e tem sinalizador próprio.

**Por que isso importa para a operação:** o CMA usa a **média**, mas a operação usa a **medição individual**. Um WIM espalhado manda caminhão legal ao posto fiscal e deixa passar sobrepeso. **A média esconde; cada caminhão sofre.** É também o que cobre em parte a transposição otimista do EMA declarada em 4.4.

**E os dois índices pedem manutenções diferentes:**

| Índice de **saúde** caindo | erro **sistemático** · a média saiu de lugar | **verificação metrológica e recalibração** |
| Índice de **repetibilidade** caindo | erro **aleatório** · as leituras espalharam | **inspeção física do sensor e da instalação** |

**Calibração corrige viés. Calibração não corrige espalhamento.** É por isso que a ação de manutenção não pode sair do índice sozinho.

### 4.7 Medir para onde vai, e com que confiança

> **É aqui que entra a Opção B da Frente 3, a análise de tendências com regressão linear simples.** As variáveis são **x = o tempo, em dias** e **y = o desvio do invariante, em percentual ou em kelvin**. Os dados de exemplo estão em 3.1.9 e em 4.9.

| Pergunta | Ferramenta | Origem no curso |
|---|---|---|
| **Qual a taxa de deriva?** | 𝛽̂₁ dos mínimos quadrados | F3 Cap 7 · F4 Cap 5 |
| **Isso é deriva ou é ruído?** | **teste t sobre o 𝛽̂₁** | F4 Cap 5 |
| **Quando cruza o limite?** | expansão de Taylor de 1ª ordem | F4 Cap 4 |
| **O prazo é confiável?** | **aceleração**: razão entre as inclinações de duas janelas · conceito da segunda derivada | F4 Cap 4 |
| **Falta quanto tempo, na escala da fila?** | prazo normalizado pelo horizonte · item 6.5 | F4 Cap 4 |
| **A reta ainda descreve o fenômeno?** | R² e análise de resíduos | F3 Cap 7 · F4 Cap 5 |
| **Algum dia está distorcendo a conta?** | alavancagem, distância de Cook, resíduos studentizados | F4 Cap 5 |

**O teste t é indispensável, e a demonstração prova.** Todo equipamento produz alguma inclinação, porque ruído nunca dá exatamente zero. **Sem o teste, o CMA alarmaria todos os ativos todos os dias.**

**E ele vira regra do modelo:** a previsão de prazo **só é emitida se a tendência passa no teste**. O bloqueio é por ausência de tendência, nunca por estar numa faixa boa.

#### As 19 fórmulas, com a origem de cada uma

**Dezesseis das dezenove saem do material do curso**, com fase, capítulo e seção ou página. **Três não saem**, e isso está dito na própria tabela, porque chamar as dezenove de "rastreadas ao curso" seria exagero.

**A tabela tem vinte linhas e dezenove fórmulas.** A linha **10b** não é fórmula nova: é a **fórmula 10 isolada para o tempo**, e aparece em linha própria porque é a conta do prazo que o item 6.5 usa.

| # | Fórmula | Expressão | Origem |
|---|---|---|---|
| 1 | **agregado diário do invariante** · média no WIM e no SCA, **mediana no SAT** | M = ( 1 / n ) × Σ pᵢ · ou o valor central da amostra ordenada | **F3 Cap 5** |
| 2 | valor de referência · **um único R no WIM e no SCA, sete R no SAT, um por dia da semana** | R = média do invariante na janela pós-calibração · no SAT, Rⱼ = média do invariante nos dias j da janela, com j de segunda a domingo | **fora do curso** · procedimento de conjunto de comparação da literatura de WIM **[10]** |
| 3 | desvio em relação à referência · **relativo no WIM e no SAT, absoluto no SCA** | d = ( M − R ) ÷ R × 100 · no SCA, **d = M − R**, em kelvin | **F3 Cap 7, p. 12** · passo 2 dos mínimos quadrados, desvios em relação às médias |
| 4 | magnitude do desvio | \| d \| | **F4 Cap 5, p. 29** · MAE usa diferenças absolutas |
| 5 | razão normalizada | z = \| d \| ÷ limite de referência | **fora do curso** · construção sobre a estrutura da norma metrológica, item 4.4 |
| 6 | índice de saúde | S = 100 × ( 1 − z ÷ 2 ) | **fora do curso** · o intervalo 0 a 100 vem do enunciado |
| 7 | reta por mínimos quadrados | 𝛽̂₁ = Σ(xᵢ−x̄)(yᵢ−ȳ) ÷ Σ(xᵢ−x̄)² · 𝛽̂₀ = ȳ − 𝛽̂₁x̄ | **F3 Cap 7, p. 12** · **F4 Cap 5** |
| 8 | soma dos quadrados dos erros | S(𝛽₀,𝛽₁) = Σ( yᵢ − 𝛽₀ − 𝛽₁xᵢ )² | **F3 Cap 7, p. 12** |
| 9 | primeira derivada como taxa | f′(x) | **F4 Cap 4, seções 3.1 e 3.2** |
| 10 | expansão de Taylor de 1ª ordem | f(x) ≈ f(x₀) + f′(x₀)(x − x₀) | **F4 Cap 4, seção 4.4** |
| 11 | segunda derivada e concavidade | f″(x) | **F4 Cap 4, seções 3.4 e 3.5** |
| 10b | **tempo até o limite**, isolado da fórmula 10 | prazo = ( limite externo − \| d \| ) ÷ \| 𝛽̂₁ \| · emitido **só quando 𝛽̂₁ tem o mesmo sinal de d** | derivada de **F4 Cap 4, seção 4.4** |
| 12 | pontos críticos | f′(x) = 0 | **F4 Cap 4, seção 3.5** |
| 13 | resíduos | eᵢ = yᵢ − ŷᵢ | **F3 Cap 7, seção 2.5.2** · **F4 Cap 5, seção 3.1** |
| 14 | coeficiente de determinação | R² = 1 − SQE ÷ SQT | **F3 Cap 7, seção 2.5.1** · **F4 Cap 5, seção 4.1** |
| 15 | teste t do coeficiente | t = 𝛽̂₁ ÷ EP( 𝛽̂₁ ) | **F4 Cap 5, seção 2.1** |
| 16 | MAE e MSE | MAE = (1/n)Σ\|yᵢ−ŷᵢ\| · MSE = (1/n)Σ(yᵢ−ŷᵢ)² | **F4 Cap 5, seção 4.1, p. 29** |
| 17 | decomposição do erro de predição | E[(Y − ψ̂(X))²] = Viés² + Variância + σ² | **F3 Cap 7, seção 2.6, p. 22** |
| 18 | alavancagem, distância de Cook, resíduos studentizados | hᵢᵢ · Dᵢ · descarte se Dᵢ > 4 ÷ n | **F4 Cap 5, seção 3.2, p. 26** |
| 19 | transformações e modelos polinomiais | log, raiz, exponencial, ou ŷ = 𝛽₀ + 𝛽₁x + 𝛽₂x² | **F3 Cap 7, seção 2.8, p. 24** |

#### Três detalhes da fórmula 10b que precisam estar escritos

**Primeiro, o sinal.** A fórmula usa **módulo nos dois lados** porque o que importa é a distância até o limite e a velocidade com que ela encolhe, e **o z do item 4.3 já trabalha com \| d \|**. Sem módulo, um equipamento derivando para baixo produziria prazo negativo.

**Segundo, a condição de emissão, e ela é a parte que importa.** O prazo **só é emitido quando 𝛽̂₁ tem o mesmo sinal do desvio de hoje**, ou seja, quando a deriva está **afastando** o equipamento da referência. Deriva que caminha **de volta** para a referência não tem prazo, porque não há cruzamento a prever. Nos nove ativos simulados todas as derivas significativas afastam, então **nenhum número da demonstração depende desta ressalva**. A fórmula é que precisa ser geral.

**Terceiro, a unidade.** No item 4.7 o **x é medido em dias**, logo o 𝛽̂₁ da fórmula sai em **pontos percentuais por dia**, ou kelvin por dia no SCA. O cenário 2 do item 3.1.9 relata o WIM-01 em **1,596 p.p. por semana**, que é a mesma taxa em outra unidade: **0,228 p.p. por dia**, e 6,42 ÷ 0,228 dá os **28 dias** da tabela. **Quem aplicar a fórmula 10b com a taxa semanal obtém semanas, não dias.**

#### Como a aceleração é calculada, e por que ela não é literalmente f″

**O README cita aceleração de 5,54×, 12,32×, 6,20× e 1,35×, e a conta precisa estar escrita.**

> **aceleração = 𝛽̂₁ da janela de tendência atual ÷ 𝛽̂₁ da janela de 30 dias anterior**

**E aqui há uma imprecisão de linguagem que vale corrigir de frente: a segunda derivada de uma reta ajustada é zero.** Uma reta não acelera. O que o modelo mede é se **a inclinação mudou entre duas janelas**, que é uma **estimativa discreta** do conceito de segunda derivada, e não o f″ de uma função contínua.

**O conceito vem do material** (F4 Cap 4, seções 3.4 e 3.5): concavidade positiva quer dizer que a taxa está crescendo, e então **o prazo calculado pela reta é otimista**. **A implementação é a razão entre duas inclinações**, porque é o que se consegue medir com reta ajustada em janela.

**E a razão tem dois casos em que não fica definida, e a regra para eles é declarada.** Se o 𝛽̂₁ da **janela anterior** não passou no teste t, não havia taxa a comparar e a aceleração **não é calculada**. Se a inclinação anterior passou no teste mas **tem sinal oposto** à atual, a razão sairia negativa e não significaria aceleração, e então o modelo **registra inversão de sentido**, que é alerta de diagnóstico e não multiplicador.

**Uma distinção que vale explicitar, porque é fácil de confundir:** o rótulo "sem tendência" do WIM-03, do SCA-02 e do SAT-03 diz que **a janela atual** não tem deriva significativa, e por isso esses ativos não têm prazo nem aceleração. **Os dois casos acima são sobre a janela anterior**, e **nenhum ativo da demonstração cai neles**: os quatro que aceleram têm as duas janelas significativas e no mesmo sentido.

**Consequência declarada:** a aceleração **não entra na chave de prioridade**, só qualifica o prazo. O item 6.12 registra isso como limitação, e o item 9.1 leva a correção para a Sprint 2.

#### Sobre a fórmula 17, e o que ela é e não é

**A fórmula 17 é a fundamentação teórica da tese**, e o alcance dela precisa ser declarado com honestidade.

**O que ela é:** a decomposição do erro esperado de um **estimador** em viés ao quadrado, variância e erro irredutível.

**O que o projeto faz com ela:** lê **viés como a deriva sistemática do sensor** e **σ² como a variação física real entre as unidades medidas**, os caminhões que passam. **Isso é uma analogia, não uma leitura literal da fórmula.** A média diária é tratada como um estimador do invariante daquele km, e nessa leitura o viés do estimador é o erro sistemático do instrumento.

**Por que a analogia se sustenta:** o que ela precisa é que **o erro do sensor seja sistemático** e que **a variação entre caminhões seja aleatória e de média zero**. Nessas condições, tirar a média encolhe o segundo termo e deixa o primeiro, que é exatamente o que o CMA explora. **Se a variação entre caminhões não for de média zero, por mudança de frota, a analogia falha**, e é por isso que o filtro de confundidor e a limitação 7 do item 4.12 existem.

**Os dois índices derivados, saúde e repetibilidade, são construções sobre estas dezenove**, e não fórmulas novas.

**Uma relação usada no projeto não está no material e não está na tabela:** σ ÷ √n, que embasa o mínimo de medições por dia. Está declarada no item 4.11.

### 4.8 Os três níveis de dado

| Nível | Um registro é | Volume | Persistido? |
|---|---|---|---|
| **Bruto** | uma medição individual | milhares por dia por ativo | **não** · é agregado na camada de Tratamento |
| **Agregado diário** | um dia por ativo: invariante, contagem e espalhamento | 1 por dia por ativo | **sim** |
| **Cadastro** | um ativo: campos registrados e calculados | 9 registros | **sim** |

**O dado bruto é documentado mesmo sem ser guardado**, porque ele é a origem da média e a arquitetura precisa mostrar onde ele entra e onde é agregado.

**Dois princípios de cadastro, decididos:**

**Nenhum campo de diagnóstico é digitado.** Condição, criticidade e prioridade são sempre **calculadas**. Se a situação do equipamento for preenchida à mão, alguém decidiu antes do sistema e o CMA perde a função.

**A contagem de medições do dia é obrigatória.** Média de 4 caminhões e média de 180 não são a mesma evidência, mesmo dando o mesmo número.

### 4.9 A demonstração: nove equipamentos simulados

#### O corredor simulado, e os números que geram a criticidade

**Os três trechos e os seus atributos são parâmetro declarado da simulação**, e estão aqui porque **é deles que sai a exposição de cada ativo no item 6.4**. Sem esta tabela, a coluna de criticidade da fila não é auditável.

| Trecho                         | Volume diário médio | Pesados por dia | Dias de neblina por ano | Ativos                   |
| ------------------------------ | ------------------- | --------------- | ----------------------- | ------------------------ |
| **A · Serra**                  | 18.000              | 5.112           | **95**                  | SCA-01 · WIM-01 · SAT-01 |
| **B · Planalto, alto volume**  | **42.000**          | **13.104**      | 8                       | SCA-02 · WIM-02 · SAT-02 |
| **C · Planalto, baixo volume** | 9.000               | 1.764           | 5                       | SCA-03 · WIM-03 · SAT-03 |

**Uma distinção que precisa ficar clara nesta tabela:** o **VDM é do segmento inteiro**, enquanto a **contagem de medições** que aparece nas demonstrações é o que **aquele sensor registra na faixa onde está instalado**. Um sensor numa faixa de rodovia de múltiplas pistas vê uma fração do VDM do segmento. **São grandezas diferentes e não devem ser comparadas entre si.**

**Confira a exposição contra os cortes do item 6.4 e ela fecha:** o trecho B é exposição **3** para o WIM, porque 13.104 passa de 10.000, e exposição **3** para o SAT, porque 42.000 passa de 30.000, **mas exposição 1 para o SCA**, porque 8 dias de neblina é menos que 10. **É o mesmo trecho valendo coisas diferentes para ativos diferentes**, que é o que o conceito exige.

**Dados simulados, com parâmetros declarados.** Histórico de **um ano** por ativo, sendo os **30 primeiros dias após a calibração** a janela de referência e os **últimos 30 dias** a janela de tendência.

**Por que um ano e não um mês.** O ciclo de calibração do WIM é de 12 a 18 meses **[6]**, então um ano é o horizonte realista entre duas verificações. E é o que torna os números coerentes: o WIM-02 acumula 15,4% na taxa que ele tem ao longo de **cerca de 280 dias**, não de um mês.

**R e M aparecem arredondados nas tabelas abaixo**, e o desvio foi calculado com os valores cheios. Refazer a divisão com os números exibidos devolve diferença na segunda casa.

**Os três HS WIM, que são os três cenários da Opção C da Frente 1, detalhados em 3.1.9:**

|                           | WIM-03         | WIM-01      | WIM-02                  |
| ------------------------- | -------------- | ----------- | ----------------------- |
| R · referência congelada  | 4,76 t         | 4,92 t      | 5,08 t                  |
| M de hoje                 | 4,875 t        | 5,392 t     | 5,862 t                 |
| desvio                    | +2,41%         | +9,58%      | +15,40%                 |
| z                         | 0,301          | 1,198       | 1,925                   |
| **ÍNDICE**                | **85,0**       | **40,1**    | **3,8**                 |
| **FAIXA**                 | **NORMAL**     | **ATENÇÃO** | **CRÍTICO**             |
| tendência significativa   | não, p = 0,967 | **sim**     | **sim**, p = 3,5 × 10⁻⁸ |
| prazo até o limite de 16% | não emitido    | **28 dias** | **11 dias**             |
| aceleração                | sem tendência  | **5,54×**   | 1,35×                   |
| índice de repetibilidade  | **4,4**        | 100,0       | 84,5                    |

**O SCA e o SAT, com as mesmas fórmulas e outros limites:**

| | índice | faixa | prazo | observação |
|---|---|---|---|---|
| **SCA-01** | **12,1** | crítico | **5 dias** | acelerando 6,20× |
| SCA-02 | 82,5 | normal | não emitido | sem alerta |
| **SCA-03** | **99,9** | normal | não emitido | **sensor travado** |
| **SAT-01** | 35,3 | atenção | 17 dias | **acelerando 12,32×** |
| **SAT-02** | 6,4 | crítico | **4 dias** | taxa estável |
| SAT-03 | 64,9 | normal | não emitido | **ocupação derivou +33,9%** |

### 4.10 Dois resultados da demonstração que mudaram o modelo

**O SCA-03 provou que índice sozinho não basta.** Sensor travado, dispersão caiu 78%, e os **dois índices** deram nota máxima: saúde **99,9** e repetibilidade **100,0**. A fórmula do IR foi construída para punir dispersão **crescendo**, e dispersão **desabando** ela lê como estabilidade perfeita. **Daí o sinalizador de travamento com limiar na ponta de baixo.**

**O SAT-03 provou que o diagnóstico pode chegar antes do índice.** Índice **64,9**, faixa normal, tendência **não significativa** (p = 0,268), e a mediana do tempo de ocupação **já derivou 33,9%** com significância total. **A deriva é grande, é estatisticamente certa, e ainda não chegou ao indicador principal.** É a tese do projeto acontecendo em número.

### 4.11 Todos os parâmetros declarados, sem fonte

**São dezesseis, e esta lista é completa.** O que vem de norma são **os limites** de cada ativo, do item 4.4, e **as fórmulas**, do material do curso. **Os limites normativos não entram nesta lista**, justamente por virem de fora. **Todo o resto é escolha deste projeto**, e a tabela abaixo não esconde nenhuma.

**E os dezesseis não são todos da mesma natureza. São três grupos, e a diferença decide o que a Sprint 2 pode mexer:**

| Grupo | Quais | O que pode acontecer com eles |
|---|---|---|
| **Dado de cadastro** | a **classe de exatidão do WIM** · **um dos dezesseis** | é leitura de documento do equipamento · **substituível desde já**, item 9.2, 3º passo |
| **Depende de desfecho** | as duas janelas, o mínimo de medições, a escolha entre média e mediana, o corte entre atenção e crítico, o zero e o limiar da repetibilidade, o segundo limiar do SAT, a significância do teste, o descarte de dia atípico, o horizonte e a forma da urgência futura · **doze dos dezesseis** | **calibráveis contra histórico real**, item 7 da onda 2 do 9.1 |
| **Valor declarado** | os **pesos de consequência**, os **cortes de exposição** e o **peso do diagnóstico confirmado** · **três dos dezesseis** | **nunca são aprendidos de dado.** São juízo de valor sobre o que importa mais, e o item 8.4 explica por quê |

**O terceiro grupo é o que sustenta a fronteira do item 8.4.** Dizer que a falha de uma estação meteorológica vale mais que a de um analisador de tráfego **não é padrão em dado, é escolha**, e aprender isso de histórico seria aprender o que a operação fez, não o que ela deveria fazer.

**Do índice e das janelas**

| Parâmetro | Valor | Raciocínio |
|---|---|---|
| janela de referência | 30 dias | **sem âncora** · nenhuma norma diz que a referência precisa de um mês |
| janela de tendência | 30 dias | casa com a de referência · a detecção de aceleração exige ao menos duas janelas |
| mínimo de medições por dia | **25% da mediana** de volume | ponto em que a precisão da média fica **duas vezes pior em desvio padrão**, pela relação σ ÷ √n |
| média ou mediana do dia | **média** no WIM e no SCA, **mediana** no SAT | a mediana resiste melhor à cauda de ocupação do laço |
| corte entre atenção e crítico | z = 1,5 | ponto médio entre os dois limites da norma |
| zero da repetibilidade | w = 2 | **dobro do MSE**, que é 1,41 vez em desvio padrão |
| limiar de travamento | w ≤ 0,5 | o mesmo fator, na direção oposta |
| segundo limiar do SAT | 5% | metade do limite publicado pela FHWA |
| classe de exatidão do WIM | **classe C** | declarada em 4.4 · a mais permissiva das três |
| significância do teste t | 5% | convenção da área, não da norma |
| limiar de descarte de dia atípico | Cook > 4 ÷ n | regra prática usual da análise de resíduos |

**Da criticidade e da fila**

| Parâmetro | Valor | Raciocínio |
|---|---|---|
| pesos de consequência | SCA 3 · WIM 2 · SAT 1 | ordenamento declarado em 6.4: vida, patrimônio, informação |
| cortes de exposição | nove valores, três por ativo | declarados em 6.4 · **nenhum vem de norma** |
| horizonte de planejamento | 30 dias | janela de planejamento de manutenção declarada em 6.5 |
| forma da urgência futura | linear no prazo | escolha de simplicidade, declarada em 6.5 |
| peso do diagnóstico confirmado | condição tratada como zero | declarado em 6.5 |

**Dezesseis escolhas num modelo de 19 fórmulas.** Nenhuma delas é número inventado para fazer um resultado aparecer: **todas são convenções declaradas, e a demonstração roda com estes valores à vista.** Trocar qualquer uma muda a fila, e é por isso que elas estão listadas em vez de embutidas.

**Cinco dos dezesseis saem de uma razão 2**, e vale dizer quais, porque a razão não é sempre a mesma coisa: a **janela de tendência** (duas janelas para medir aceleração), o **mínimo de medições** (dobro do erro em desvio padrão), o **zero da repetibilidade** (dobro do MSE), o **limiar de travamento** (metade do MSE) e o **segundo limiar do SAT** (metade do limite publicado).

**Os outros onze são convenção da área ou escolha declarada deste projeto**, e a tabela acima diz, linha por linha, qual é qual. **Nenhum deles é número inventado para fazer um resultado aparecer:** todos estão à vista, e trocar qualquer um muda a fila.

**Aviso de fonte:** a relação σ ÷ √n **não está no material do curso**. Entra como raciocínio declarado, não como citação.

### 4.12 Limitações declaradas do modelo

1. **Não mede exatidão, mede mudança.** A verificação metrológica continua necessária.
2. **A previsão linear vale num intervalo próximo.** Semanas, não meses. É a ressalva da própria expansão de Taylor.
3. **O índice não ordena ativos já fora do limite.** Todos ficam em zero, e é a fila do item 6 que os separa.
4. **Sem calibração aprovada não há referência, e sem referência não há modelo.**
5. **Os três limites são transpostos, não literais.** Declarado em 4.4, com a grandeza original de cada um nomeada. **A do SCA é a mais frágil.**
6. **Nenhum dos três invariantes é constante no sentido estrito.** Declarado em 4.1: o eixo direcional recebe carga pelo pino-rei, a diferença entre estações varia com a atmosfera, e a proporção de pesados tem ciclo semanal. **O modelo depende da média, não da leitura.**
7. **O filtro reduz o confundidor, não elimina.** Mudança dentro da própria classe filtrada moveria a média.
8. **A referência herda o período que a construiu.** Contaminação aparece como **degrau**, não como deriva, e a análise de resíduos separa os dois.
9. **O índice do SCA cobre temperatura.** Visibilidade e os demais sensores têm sinalizador, não nota, e o item 6.4 declara a consequência disso para a criticidade.
10. **A previsão é condicional à linearidade** da deriva.
11. **Os p-valores são otimistas.** Uma série com deriva tem **resíduos autocorrelacionados**, e os mínimos quadrados supõem resíduos independentes. O erro padrão do 𝛽̂₁ sai subestimado, e com ele o p-valor. **O teste continua separando deriva de ruído, mas a significância relatada é limite superior de confiança, não valor exato.** Corrigir isso exige método fora do material da Fase 4 e é item da Sprint 2.

---

## 5. Diagrama da arquitetura do Centro Inteligente de Monitoramento de Ativos

![Arquitetura do CMA](arquitetura-cma.png)

*Diagrama gerado com Graphviz. A fonte está no repositório, em `arquitetura-cma.dot`, e a imagem foi produzida com `dot -Tpng -Gdpi=120 arquitetura-cma.dot -o arquitetura-cma.png`.*

### 5.1 As cinco camadas

| Camada | O que o CMA faz nela |
|---|---|
| **1 · Aquisição** | pesagens individuais do WIM, leituras de 1 minuto do SCA, eventos de veículo do SAT · **nível bruto, não persistido** |
| **2 · Tratamento** | filtro de confundidor: **classe 3S2 no WIM, condição atmosférica no SCA, dia da semana no SAT** · descarte de outliers por distância de Cook · verificação do mínimo de medições |
| **3 · Modelagem** | invariante do dia, contagem e espalhamento · desvio contra R · razão z · reta por mínimos quadrados · **teste t de significância** |
| **4 · Diagnóstico** | **índice de saúde** · **índice de repetibilidade** · faixa · prazo por Taylor · aceleração · sinalizadores de travamento, incoerência e ocupação |
| **5 · Decisão** | **camada de bloqueio** e **fila ordenada pela chave de prioridade** · justificativa e ação recomendada |

### 5.2 O que o diagrama mostra e um desenho genérico não mostraria

**A redução de volume entre as camadas 1 e 2.** Entram **milhares de medições por dia**; sai **um registro por ativo por dia**. É a decisão mais visual do projeto.

**R e MSE₀ entram por fora.** Eles não vêm do fluxo diário, vêm do ciclo de calibração e **congelam**. É o que explica o modelo funcionar sem conhecer o valor verdadeiro.

**A Decisão tem duas saídas, não uma.** Bloqueio por um caminho, virando ação imediata; fila ordenada por outro.

**O machine learning está ao lado do fluxo, não dentro dele.** Nenhuma seta tracejada é elo da corrente. **Tape o bloco inteiro e a cadeia continua fechando**, do sensor até a fila.

**E o histórico se acumula no próprio CMA.** A camada de Tratamento guarda um registro por ativo por dia, e é esse acúmulo que alimenta os blocos de aprendizado do item 8.3.

### 5.3 Estado "construindo referência"

Um detalhe que o diagrama carrega e é fácil de esquecer: **nos 30 dias seguintes a uma calibração, o equipamento ainda não tem índice**, porque não existe desvio sem referência. Ele entra em estado próprio, e **sem esse estado um equipamento recém-calibrado apareceria como falha de dado.**

---

## 6. Regras de diagnóstico, classificação e priorização de manutenção

> **Este é o resultado da Opção A da Frente 3.**

### 6.1 Por que o índice de saúde não é a fila

O enunciado separa as duas coisas em dois itens, e o projeto respeita essa separação porque **ela é real**:

| **Item 4** | **indicadores** para acompanhar a condição | o índice de saúde |
| **Item 6** | **regras** de classificação e priorização | **a fila** |

**O índice mede condição. A fila ordena atendimento.** A demonstração provou que confundir os dois quebra o sistema: **o SCA-03 tem o melhor índice do corredor, 99,9, com o sensor travado.**

É a frase do kickoff acontecendo: **um alarme técnico, isoladamente, não representa a prioridade real de atendimento.**

### 6.2 Classificação: as quatro faixas

A classificação já está definida no item 4.5 e não se repete aqui: **normal, atenção, crítico e inválido**, com **dois cortes vindos da norma de cada ativo e o do meio como média aritmética**, que é escolha do projeto e está declarada no item 4.11.

### 6.3 Diagnóstico: o que está errado, e não só o quanto

**O diagnóstico sai de qual indicador acusou, e isso decide qual equipe chamar:**

| Indicador que acusou | O erro é | **Ação recomendada** |
|---|---|---|
| **índice de saúde** caindo | sistemático · a média saiu de lugar | **verificação metrológica e recalibração** |
| **repetibilidade** caindo | aleatório · as leituras espalharam | **inspeção física do sensor e da instalação** |
| **travamento** | o sensor parou de medir | **inspeção física imediata** · lente, vedação, alimentação |
| **mediana de ocupação** derivando, no SAT **[17]** | sensibilidade da placa de laço | **ajuste de sensibilidade** |
| **incoerência de neblina**, no SCA **[14]** | desacordo entre visibilidade e umidade | **verificar qual dos dois sensores** |

**A mediana de ocupação não é indicador inventado:** existe algoritmo publicado que avalia **quão bem a sensibilidade de um laço está ajustada calculando a mediana diária do tempo de ocupação** reportado pelo próprio sensor **[17]**. **O projeto usa o método como diagnóstico porque ele aponta a peça, e não como índice porque ele não tem limite publicado.**

**E há um segundo nível de diagnóstico, no SCA e no SAT: o padrão de quais variáveis divergem aponta a peça.** No SCA, se só a temperatura diverge é o sensor ou o abrigo; se temperatura e orvalho divergem juntos é a ventilação da caixa; se tudo diverge, inclusive pressão, é a estação como um todo. **Custo zero: é a mesma conta rodando em entradas diferentes.**

**Os exemplos de aplicação das regras estão em 3.1.9**, nos três cenários operacionais, em 6.9, na justificativa que viaja com cada posição da fila, e em **6.10**, onde cada um dos nove ativos recebe a sua ação.

### 6.4 Criticidade: consequência vezes exposição

A ISO 55000 define ativo crítico como aquele com **potencial de impactar significativamente o alcance dos objetivos** da organização, e registra que um ativo pode ser crítico quanto à **segurança**, ao meio ambiente ou ao desempenho **[20]**. **A criticidade é relativa ao objetivo da organização. E o objetivo nº 1 de uma concessão rodoviária, adotado neste projeto, é a vida.**

A fórmula padrão de gestão de ativos é **consequência vezes probabilidade** **[20] [22]**. E a literatura de risco em ativos de transporte acrescenta a peça decisiva: a probabilidade de um ativo rodoviário ser atingido depende do **volume diário médio esperado, da proporção de veículos pesados e das características da via onde o ativo está localizado** **[21]**. **A localização faz parte da criticidade**, e é isso que o projeto retira dessa fonte.

**Ressalva de escopo, declarada.** O trecho citado trata de **um caso específico, o de pilar de ponte atingido por veículo pesado**, e não de ativo rodoviário em geral. **Ele não fala de neblina**, que é a exposição do SCA. O que a fonte sustenta é o **princípio** de que a exposição de um ativo depende de volume, composição do tráfego e características da via. **A aplicação desse princípio aos três ativos deste projeto, e a escolha de dias de neblina como exposição do SCA, são construção do projeto**, e os cortes estão declarados em 4.11.

> **Criticidade = Consequência × Exposição**

**Consequência: o risco que aquele tipo de ativo guarda.** A justificativa de cada nota está na camada 1 do item 3.1.5.

| **SCA** | pode **impedir o acionamento do comboio** em neblina **[15]** · **risco direto de vida** | **3** |
| **WIM** | deixa passar sobrepeso · risco difuso de vida, dano ao pavimento, autuação contestável **[3]** | **2** |
| **SAT** | distorce dado de planejamento · **sem risco direto** | **1** |

**A ordem não é arbitrária:** vida antes de patrimônio, patrimônio antes de informação.

**Exposição: medida contra o perigo específico de cada ativo.** Esta é a parte que faz a criticidade variar **por instalação**, e não por tipo:

| **SCA** | dias por ano com visibilidade abaixo do limiar | < 10 = 1 · 10 a 60 = 2 · ≥ 60 = 3 |
| **WIM** | veículos pesados por dia no segmento | < 2.000 = 1 · 2.000 a 10.000 = 2 · ≥ 10.000 = 3 |
| **SAT** | volume diário médio do segmento | < 10.000 = 1 · 10.000 a 30.000 = 2 · ≥ 30.000 = 3 |

**Consequência disso: o mesmo trecho tem exposição diferente para ativos diferentes.** O planalto de alto volume é exposição 3 para o WIM e para o SAT, e exposição 1 para o SCA, porque lá quase não tem neblina. **É o que o conceito exige.**

**Escala ordinal de 3 níveis, com cortes declarados.** **Escala contínua sobre dado fictício produziria precisão falsa.**

### 6.5 Urgência: o que já está errado e o que vai estar

**O kickoff diz, na página 13, que a decisão de manutenção precisa considerar três coisas: condição do equipamento, probabilidade de falha e consequência operacional.** As três entram aqui, e a **condição** é a que o modelo quase deixou de fora.

#### O problema que a urgência resolve

Um ativo pode exigir atendimento por **dois motivos diferentes**, e eles não se parecem:

| **O problema vai acontecer** | a condição ainda está boa, mas a deriva tem prazo curto para cruzar o limite |
| **O problema já está acontecendo** | um indicador já está fora, e o dano é de hoje, não de daqui a um mês |

**O segundo caso é a razão de o projeto ter dois índices e três sinalizadores.** Uma fila que só olha o primeiro caso joga para o fim da lista exatamente os ativos que o CMA foi feito para achar.

> **Urgência = o maior entre a urgência presente e a urgência futura**, numa escala de 0 a 1

#### Urgência presente: quão ruim está agora

> **urgência presente = ( 100 − C ) ÷ 100**, onde **C é o pior indicador de condição do ativo**

**C é o menor valor entre o índice de saúde e o índice de repetibilidade.** E um **diagnóstico confirmado**, ou seja, um sinalizador que passou no teste de significância, **conta como C = 0**, porque ali o defeito não é previsão, é constatação.

**Duas coisas precisam ser declaradas aqui, e a segunda é uma fragilidade.**

**Primeira: C = 0 não é um índice de saúde valendo zero.** É a afirmação de que **a condição ruim está confirmada por medição com significância estatística**, e não estimada. O item 6.3 diz que a mediana de ocupação **não vira índice**, porque índice exige limite publicado e ela não tem; **isso continua valendo**. O que ela produz é **evidência de condição**, que é outra coisa e é o que a urgência presente consome.

**Segunda: o índice de repetibilidade só foi calculado para os três WIM e para o SCA-03.** Nos outros cinco ativos, **o C da tabela abaixo veio do índice de saúde**, assumindo que a repetibilidade deles era maior. **Isso é premissa declarada, não resultado verificado**, e fecha quando o pipeline da Sprint 2 calcular o IR dos nove.

#### Urgência futura: quanto tempo falta

> **urgência futura = 1 − ( prazo ÷ horizonte )**, travada em [ 0 , 1 ]
>
> **Vale zero quando a tendência não passa no teste t**, porque sem tendência significativa não existe prazo.

**Por que a urgência é uma função do prazo, e não uma probabilidade estatística.** O caminho natural seria estimar P(𝛽₁ ≥ c) reusando o erro padrão do 𝛽̂₁, que o teste t já calcula. **Esse caminho foi testado e descartado, e o motivo é numérico:** com 30 pontos diários o erro padrão fica pequeno, e a probabilidade resultante assume **0% ou mais de 98% em todos os ativos do corredor**, sem valores intermediários. Multiplicar a criticidade por um número que só tem dois estados **não é ponderar risco, é ligar e desligar**, e a chave voltaria a ser criticidade com um filtro.

**A urgência futura gradua onde a probabilidade não graduava.** Um prazo de 4 dias e um de 28 dias deixam de valer a mesma coisa. E o kickoff admite os dois caminhos, porque pede "estimar **a probabilidade ou o risco** de falha". A contrapartida está declarada: **ela não é probabilidade medida, é função declarada do prazo**, e o item 9.1 coloca a probabilidade treinada em intervenções reais na Sprint 2.

**E o zeramento é regra escrita, não exceção aplicada por fora.** Ativo sem tendência significativa **não tem prazo**, logo não tem urgência futura, e a fórmula devolve zero por definição e não por decreto.

#### Os valores dos oito ativos da fila

**São oito e não nove porque o SCA-03 está travado**, e ativo travado vai para a camada de bloqueio do item 6.6, que não usa urgência.

| Ativo | pior indicador **C** | **urg. presente** | prazo | **urg. futura** | **URGÊNCIA** |
|---|---|---|---|---|---|
| **WIM-02** | 3,8 · saúde | **0,962** | 11 d | 0,633 | **0,962** |
| **WIM-03** | 4,4 · **repetibilidade** | **0,956** | sem tendência | 0,000 | **0,956** |
| **SAT-02** | 6,4 · saúde | **0,936** | 4 d | 0,867 | **0,936** |
| **SCA-01** | 12,1 · saúde | **0,879** | 5 d | 0,833 | **0,879** |
| **SAT-03** | 0 · **diagnóstico confirmado** | **1,000** | sem tendência | 0,000 | **1,000** |
| **SAT-01** | 35,3 · saúde | **0,647** | 17 d | 0,433 | **0,647** |
| **WIM-01** | 40,1 · saúde | **0,599** | 28 d | 0,067 | **0,599** |
| SCA-02 | 82,5 · saúde | 0,175 | sem tendência | 0,000 | **0,175** |

**Uma observação honesta sobre esta tabela: nos oito ativos, a urgência presente venceu a futura em todos.** Isso é propriedade **destes dados**, não da fórmula. A urgência futura manda quando um ativo ainda está em boa condição e tem prazo curto, que é o caso de um equipamento derivando rápido logo depois de calibrado. **Nenhum dos oito está nesse estado.**

**O horizonte é parâmetro declarado: 30 dias.** Horizonte diferente produz fila diferente, e isso é correto: equipe que planeja uma semana tem outra prioridade que equipe que planeja um mês.

**E o prazo é condicional à linearidade**, porque sai da expansão de Taylor de primeira ordem.

### 6.6 A chave de prioridade e as duas camadas

> **Chave = Criticidade × Urgência**

É a fórmula da literatura de gestão de ativos, **consequência vezes probabilidade** **[20] [22]**, com cada fator vindo de onde deve vir, e com a urgência carregando a condição medida além da chance de cruzar o limite.

#### Como ela responde ao que o kickoff pede

O deck de kickoff **[26]** descreve a camada de Decisão como "fila priorizada por **risco × criticidade × impacto**", e a página 13 nomeia os três insumos da decisão. **Os dois fatores da chave cobrem os três nomes**, e o mapeamento está escrito para não depender de interpretação:

| **Condição do equipamento** | entra na **urgência presente**, pelo pior indicador do ativo |
| **Probabilidade de falha** · risco | entra na **urgência futura**, pelo prazo dentro do horizonte |
| **Consequência operacional** · impacto | entra na **criticidade**, como consequência vezes exposição |

**O projeto usa dois fatores e não três porque consequência e impacto são a mesma coisa neste modelo**, e multiplicá-la duas vezes contaria o mesmo peso em dobro.

**A fila tem duas camadas:**

| **Camada 1 · Bloqueio** | **risco de a operação parar** · sai da fila e vira ação imediata |
| **Camada 2 · Fila ordenada** | ordenada pela chave |

**O que é bloqueio:** sensor **travado**, que parou de medir e não tem dado para avaliar; e medição **acima do limite legal de operação**, que no WIM é z > 2 e é inválida **agora**.

**Por que bloqueio não é nota.** Um ativo travado não tem grau: ele não está "pior" que outro, **está fora**. Dar nota a ele o colocaria em competição com ativos que ainda funcionam, e a demonstração mostrou o absurdo disso.

**O que não é bloqueio, por decisão de projeto:** **repetibilidade baixa vai para a fila**, com **justificativa obrigatória**. Um ativo nessa condição continua medindo e continua entregando média correta, mas o operador precisa entender o grau do problema e a causa. **É o cenário 1 do item 3.1.9.**

**E ir para a fila aqui significa competir de verdade, não ficar no fim dela.** A repetibilidade entra na chave pela **urgência presente** do item 6.5, que usa **o pior dos dois índices do ativo**. É por isso que o WIM-03, com saúde 85,0 e repetibilidade 4,4, aparece em quinto e não em último.

### 6.7 A fila dos nove ativos

**Camada 1 · Bloqueio**

| Ativo | Trecho | Motivo |
|---|---|---|
| **SCA-03** | planalto baixo | **sensor travado** · dispersão caiu 78% |

**Camada 2 · Fila ordenada, horizonte de 30 dias**

| #     | Ativo      | **Chave** | Criticidade | Urgência | Saúde | Faixa   | O que manda neste ativo                                               |
| ----- | ---------- | --------- | ----------- | -------- | ----- | ------- | --------------------------------------------------------------------- |
| **1** | **SCA-01** | **7,91**  | 9 = 3×3     | 0,879    | 12,1  | crítico | condição crítica em trecho de maior consequência · 5 dias             |
| **2** | **WIM-02** | **5,77**  | 6 = 2×3     | 0,962    | 3,8   | crítico | quase no limite legal, no trecho de maior volume de pesados · 11 dias |
| **3** | **SAT-02** | **2,81**  | 3 = 1×3     | 0,936    | 6,4   | crítico | condição crítica e **prazo mais curto do corredor** · 4 dias          |
| **4** | **WIM-01** | **2,40**  | 4 = 2×2     | 0,599    | 40,1  | atenção | deriva confirmada e **acelerando 5,54×** · 28 dias                    |
| **5** | **WIM-03** | **1,91**  | 2 = 2×1     | 0,956    | 85,0  | normal  | **repetibilidade em 4,4** · a média está certa e cada pesagem não     |
| **6** | **SAT-01** | **1,29**  | 2 = 1×2     | 0,647    | 35,3  | atenção | deriva confirmada, acelerando 12,32× · 17 dias                        |
| **7** | **SAT-03** | **1,00**  | 1 = 1×1     | 1,000    | 64,9  | normal  | **ocupação derivou 33,9% com significância** · diagnóstico confirmado |
| 8     | SCA-02     | **0,53**  | 3 = 3×1     | 0,175    | 82,5  | normal  | nada acusado · é o único ativo nessa situação                         |

**Nenhum ativo tem chave zero, e nenhum é descartado.** O último da fila é o único que não tem nada acusado por indicador nenhum.

**Regra de desempate, declarada:** chaves iguais se separam primeiro pela **criticidade**, depois pelo **pior indicador de condição**, e depois pelo **prazo**. Nesta demonstração não houve empate.

### 6.8 Os dois conflitos que a regra resolve, e são o teste dela

#### Conflito 1 · o prazo mais curto não ganha

**O SAT-02 está em pior condição que o SCA-01: índice 6,4 contra 12,1, e urgência 0,936 contra 0,879. E mesmo assim o SCA-01 ficou em primeiro.**

**Por quê:** criticidade **9 contra 3**. A urgência do SAT-02 é maior, e **a criticidade três vezes maior do SCA-01 vira o resultado**: 9 × 0,879 = 7,91 contra 3 × 0,936 = 2,81.

Um analisador de tráfego no planalto perde para uma estação meteorológica na serra **porque a falha de um distorce planejamento e a falha do outro impede o acionamento de comboio em neblina, num trecho com 95 dias de neblina por ano.**

**A pior condição não ganhou. Ganhou a consequência maior no trecho onde o ativo está.** É o critério da vida saindo de uma multiplicação, não de uma opinião.

**Uma observação de precisão, porque ela importa:** o SAT-02 também tem o prazo mais curto do corredor, 4 dias contra 5. **Mas o prazo não participou desta decisão**, porque nos oito ativos da fila a urgência presente venceu a futura, como o item 6.12 declara. **Quem disputou aqui foram a condição de hoje e a criticidade, e não o prazo.**

#### Conflito 2 · o ativo em faixa normal que sobe na fila

**O WIM-03 está em faixa NORMAL, com índice de saúde 85,0, e ficou em quinto, à frente de um ativo em faixa atenção e de dois em faixa normal.**

**Por quê:** a repetibilidade dele está em **4,4**. A média do eixo direcional está certa, e **as pesagens individuais não estão**. Como a triagem de sobrepeso usa a pesagem individual e não a média, **o dano é de hoje**: caminhão legal sendo mandado ao posto e sobrepeso passando.

**Esse caso é o teste mais duro da fila, e por um motivo específico.** Uma chave que só olhasse deriva colocaria o WIM-03 em último, porque ele não tem tendência nenhuma: a dispersão já cresceu e está parada lá. **O sistema teria achado o defeito e enterrado o achado.** É a frase do kickoff acontecendo ao contrário, e foi para isso que a urgência presente do item 6.5 existe.

**O SAT-03 é o mesmo caso com outro indicador.** Índice 64,9, faixa normal, tendência não significativa, e **a mediana do tempo de ocupação já derivou 33,9% com significância total**. Ele fica em sétimo porque a consequência de um analisador de tráfego é a menor das três, **não porque o problema dele seja menos real.**

### 6.9 A justificativa que viaja com cada posição

**A fila não entrega só posição.** Cada entrada carrega a explicação do grau do problema e da causa provável, em **cinco campos**, montados a partir dos próprios números do modelo:

| 1 | o índice e a faixa, com o número que os gerou |
| 2 | o que a tendência diz, com a significância |
| 3 | o prazo, e se ele é otimista |
| 4 | a criticidade, **com o valor de exposição que a produziu** |
| 5 | **a ação recomendada, derivada de qual indicador acusou** |

**Exemplo, o WIM-03 na posição 5:**

> Índice de saúde **85,0**, faixa normal: a média do eixo direcional está a 2,41%, bem dentro do limite de verificação. **Mas a repetibilidade está em 4,4**: o espalhamento das pesagens **quase dobrou em MSE** em relação ao período de referência, o que é **1,4 vez em desvio padrão**. **A média está certa e as pesagens individuais não.** Como a triagem usa a pesagem individual, caminhão legal pode estar sendo mandado ao posto e sobrepeso pode estar passando. **Ação: inspeção física do sensor e do pavimento. Recalibração não resolve espalhamento.**

Isso atende o pedido de **registro rastreável de cada decisão** e de **recomendação de ação de manutenção**.

### 6.10 Das regras à ação: as quatro palavras do enunciado

> **É o fecho da Opção A da Frente 3.** O enunciado pede que os critérios de condição e criticidade sejam usados para recomendar ações como **monitorar, inspecionar, programar manutenção ou priorizar atendimento**. As quatro já existem espalhadas nos itens anteriores; aqui elas viram regra.

**As quatro palavras não estão no mesmo eixo, e é daí que vem toda a confusão.** **Monitorar, programar e priorizar respondem "quando".** **Inspecionar responde "o quê".** São perguntas diferentes, e por isso um ativo pode receber uma de cada sem que haja conflito.

**Eixo 1 · o quando, e ele sai da faixa do item 4.5**

| Condição | Ação | Por quê |
|---|---|---|
| **camada de bloqueio**, do item 6.6 | **priorizar atendimento** | o ativo não está medindo · nada do que ele reporta vale |
| faixa **crítico** ou **inválido** | **priorizar atendimento** | passou de z = 1,5 · está se aproximando do limite externo |
| faixa **atenção**, ou **urgência futura vencendo a presente** | **programar manutenção** | há deriva, e o prazo cabe na janela de 30 dias do item 6.5 |
| faixa **normal**, mas **o eixo 2 acusou** | **programar manutenção** | há trabalho a fazer, e nenhuma pressa vinda da faixa |
| faixa **normal** e **nada acusado** | **monitorar** | não há o que agendar |

**Os cortes deste eixo não são novos nem inventados: são os mesmos do item 4.5**, com z = 1 e z = 2 vindos da norma e z = 1,5 declarado em 4.11. **Prazo e posição na fila não entram aqui**, e é isso que resolve a dúvida de por que um ativo com 17 dias é programar e um com 4 dias é priorizar: **não é o prazo que decide, é a faixa.** O SAT-01 está em atenção e o SAT-02 está em crítico.

**Eixo 2 · o quê, e ele sai do diagnóstico do item 6.3**

| O que acusou | Ação | A palavra do enunciado |
|---|---|---|
| **repetibilidade** caindo, **travamento**, ocupação derivando ou incoerência entre sensores | inspeção física, ajuste de sensibilidade ou verificação de qual sensor | **inspecionar** |
| **índice de saúde** caindo | verificação metrológica e recalibração | é a manutenção que o eixo 1 agenda |

**E monitorar é o estado de quem não acusou nada em eixo nenhum.** É o único ativo do corredor nessa situação, e o item 6.7 o deixa em último justamente por isso.

**Os nove ativos pela regra, e nenhum fica ambíguo**

| Ativo | Eixo 1 · quando | Eixo 2 · o quê |
|---|---|---|
| **SCA-03** | **priorizar** · bloqueio | **inspecionar** · travamento |
| **SCA-01** | **priorizar** · crítico | verificação metrológica |
| **WIM-02** | **priorizar** · crítico | verificação metrológica |
| **SAT-02** | **priorizar** · crítico | verificação metrológica |
| **WIM-01** | **programar** · atenção | verificação metrológica |
| **SAT-01** | **programar** · atenção | verificação metrológica |
| **WIM-03** | **programar** · normal, mas o eixo 2 acusou | **inspecionar** · repetibilidade em 4,4 |
| **SAT-03** | **programar** · normal, mas o eixo 2 acusou | **inspecionar** · ocupação, diagnóstico confirmado |
| SCA-02 | **monitorar** · nada acusado | nada a fazer |

**Três coisas desta regra precisam estar declaradas.**

**Primeira: o mapeamento é deste projeto.** As quatro ações são as que **o enunciado nomeia**, e **nenhuma norma publica este encaixe**. O que vem de fora são os cortes de faixa do item 4.5; a ligação deles às quatro palavras é construção do CMA, como os parâmetros do item 4.11.

**Segunda: o eixo 2 funciona mesmo em faixa normal, e é deliberado.** O **WIM-03 tem índice de saúde 85,0 e faixa normal**, e ainda assim é inspeção física, porque a repetibilidade dele está em 4,4. O **SAT-03 também está em faixa normal** e tem diagnóstico confirmado por medição. **A faixa descreve a média; o diagnóstico descreve o equipamento.** Se o eixo 2 dependesse da faixa, os dois modos de falha que os itens 4.6 e 4.10 existem para pegar passariam batido.

**Terceira: a ação é o regime, a fila é a ordem.** Quatro ativos recebem "priorizar atendimento", e eles não são atendidos ao mesmo tempo: **a fila do item 6.7 ordena dentro do regime**, pela chave. O SCA-01 vem antes do WIM-02 não porque a ação seja diferente, mas porque a criticidade do trecho dele é maior. **São respostas a perguntas diferentes, e confundir as duas foi exatamente o que produziu a ambiguidade que esta regra corrige.**

**E a ação viaja com a justificativa do item 6.9**, não sozinha. O operador que recebe "programar manutenção" no WIM-01 recebe junto o prazo de 28 dias, a marca de **otimista** pela aceleração de 5,54× e o motivo da posição. **Ação sem o porquê é ordem; ação com o porquê é decisão auditável**, e é a diferença que o item 3.1.7 usa para justificar o CMA inteiro.

### 6.11 Os três fatores do FMEA, e onde cada um entra

O FMEA clássico usa **Severidade × Ocorrência × Detecção**, e a própria literatura registra que o número resultante **ordena a lista mas não deve ser o único critério** **[22]**. Neste projeto:

| **Severidade** | na **Consequência** da criticidade |
| **Ocorrência** | na **urgência**, pelo que já está fora e pelo prazo até o limite |
| **Detecção** | **não entra na chave** · vira **qualificador de confiança** |

**Por que a detecção muda de papel.** No FMEA clássico, detecção ruim **aumenta** a prioridade. **Mas este sistema existe justamente para melhorar a detecção.** Se ela entrasse na chave, seria circular: a ferramenta mudaria o valor do fator que ela usa para se priorizar. **É o quarto benefício do item 3.1.7 aparecendo como regra.**

**E a detectabilidade varia por ativo, com número:** o SAT tem milhares de leituras por dia e detecção excelente; o WIM, dezenas de 3S2 por dia; o teste de neblina do SCA no planalto tem poucos eventos por ano e **detecção ruim**. Um ativo com detecção ruim tem a previsão marcada como de **baixa confiança**, em vez de subir na fila. Os instrumentos já existem no modelo: **R², p-valor e contagem de leituras do dia.**

**E é aqui que a redundância entra.** É comum tratar redundância como fator de criticidade, **e este raciocínio é construção do projeto**: nenhuma das fontes de FMEA usadas aqui trata de redundância, como a entrada 22 declara. **Mas redundância protege contra indisponibilidade, não contra medição errada:** se um WIM para, o redundante assume; **se um WIM deriva, o redundante não ajuda**, porque a operação usa um dos dois e não sabe qual está certo. **O que a redundância faz de verdade é melhorar a detectabilidade**, porque dois sensores discordando são sinal de deriva. **Então ela entra na confiança, não na criticidade.**

### 6.12 Limitações declaradas da priorização

1. **A aceleração não entra na chave.** Ela qualifica o prazo como otimista e aparece na justificativa, mas não muda a posição. **O SAT-01 acelera 12,32× e fica em sexto.** Incorporar a segunda derivada ao prazo antes de calcular a urgência futura é item da Sprint 2.
2. **A urgência presente dominou nos oito ativos da fila.** A urgência futura só manda quando um ativo está em boa condição e com prazo curto, e **nenhum dos oito está nesse estado**. O termo existe e é declarado, mas esta demonstração não o exercita.
3. **O horizonte é parâmetro declarado**, e horizonte diferente produz fila diferente.
4. **A escala de criticidade é ordinal**, por escolha deliberada.
5. **Os cortes de exposição são declarados**, não retirados de norma. **A literatura sustenta quais variáveis usar [21]; ela não publica onde cortar.**
6. **A consequência é por tipo de ativo**, então dois ativos do mesmo tipo só se diferenciam pela exposição.
7. **A consequência do SCA é da estação inteira, e o índice cobre a temperatura.** A nota 3 vem do acionamento de comboio, que depende do sensor de **visibilidade** **[15]**, enquanto o índice, o prazo e a urgência vêm da **temperatura** **[12]**. **O SCA-01 está em primeiro por uma consequência que o índice dele não mede.** A posição se defende pelo ativo, não pelo sensor, e fechar essa distância exige um invariante de visibilidade, que é item da Sprint 2.
8. **A rede de comunicação não está na fila.** Ela é fornecedor de contexto, como declarado em 2.4 e descrito em 3.1.2: seu papel é **impedir alarme falso em massa** quando o enlace cai, não disputar posição.

---

## 7. Proposta das funcionalidades e visualizações do painel operacional

> **Escopo:** esta Sprint entrega a **proposta**. O painel é construído no protótipo da Sprint 2.

### 7.1 Duas perguntas, duas pessoas, uma tela

| **Equipe de manutenção** | **o que eu faço hoje, nesta ordem, e por quê** |
| **Gestão** | quantos ativos estão bem, onde dói mais, para onde o conjunto está indo |

**Decisão de produto: um painel só.** A gestão lê a **faixa de resumo** no topo, a equipe trabalha a **lista** abaixo. Dois painéis separados dobrariam o trabalho e dividiriam a verdade em duas telas que podem discordar.

### 7.2 Tela inicial: a fila de atendimento

**A primeira tela não é um gráfico, é a fila**, porque a primeira pergunta de quem abre o painel é operacional.

**E tem que ser a fila, não a lista ordenada por índice.** Uma tela que ordena por índice contradiz a seção 6.1.

| **Faixa de resumo**, no topo | ativos por faixa · **bloqueios ativos** em destaque · ativos sem dado suficiente · prazo mais curto do corredor |
| **Bloco 1 · bloqueios** | separado e acima · cada um com motivo e ação imediata |
| **Bloco 2 · fila ordenada** | ativo, trecho, **chave**, criticidade com os dois fatores, **urgência com o indicador que a produziu**, os dois índices, faixa, prazo e selos |

**Clicar na linha abre o detalhe do ativo**, com a justificativa de cinco campos da seção 6.9 e o registro rastreável: qual dado gerou a conclusão, em que dia e com que confiança.

### 7.3 As três visões exigidas pelo enunciado

**Visão 1 · Gráfico de tendências**

| a série do **desvio** ao longo do tempo, não a grandeza bruta |
| **a reta ajustada** e **as duas linhas de limite**, com as faixas sombreadas |
| **o ponto previsto de cruzamento**, marcado na data |
| **os dias descartados**, em cinza, com o valor de Cook ao passar o mouse |
| o selo de aceleração e a confiança: R² e p-valor |

**Por que mostrar os dias descartados em vez de escondê-los:** descarte silencioso é o mesmo problema do dado insuficiente. **Quem olha precisa ver que houve descarte e poder discordar.**

**Visão 2 · Comparação dos índices de saúde**

**Com uma diferença obrigatória pelo modelo: são dois índices por ativo, não um.**

| | saúde | repetibilidade |
|---|---|---|
| WIM-01 | 40,1 | **100,0** |
| WIM-03 | **85,0** | **4,4** |
| SCA-03 | **99,9** | **100,0** · e o sensor está travado |

**O WIM-03 inverte: o ativo mais saudável na média é o pior na repetibilidade.** Com um indicador só na tela, ele passa batido.

**Visão 3 · Visualização da localização dos ativos monitorados**

**O mapa segue a mesma regra de cor do resto do painel: cor é faixa de condição, e a prioridade aparece como número no marcador.** O item 7.4 explica por que um canal visual não pode carregar dois significados.

**E isso não recria o problema do SCA-03**, que é o ativo travado com índice 99,9. Ele **não entra na escala de cor**: bloqueio tem marcador próprio, fora da escala, como a tabela abaixo mostra. **O que resolve o SCA-03 é o marcador de bloqueio, não trocar o significado da cor.**

| **bloqueios** | marcador próprio, **fora da escala de cor** |
| **demais ativos** | **cor pela faixa** · **número da posição na fila dentro do marcador** |
| **sem dado suficiente** | marcador vazado · a ausência fica visível |

Ao selecionar um segmento, o mapa mostra os dados de exposição que entraram na criticidade, **para o usuário conferir de onde veio o número.**

### 7.4 A linguagem visual: um canal, um significado

| **cor** | **a faixa de condição**, e só isso |
| **posição na lista** | **a prioridade** |
| **selo ou ícone** | aceleração, baixa confiança, alerta de diagnóstico |
| **marcador vazado** | ausência de dado |

**Sem essa regra, cor passa a significar três coisas ao mesmo tempo e a tela fica ilegível.** É o erro mais comum em painel de manutenção.

### 7.5 Os estados que a tela precisa representar

| **normal · atenção · crítico · inválido** | as quatro faixas |
| **bloqueado** | travado ou fora do limite legal · fora da escala |
| **dado insuficiente** | o silêncio tem que virar sinal |
| **construindo referência** | o mês após a calibração, em que o ativo ainda não tem índice |
| **baixa confiança** | detectabilidade ruim marca a previsão |
| **acelerando** | o prazo mostrado é otimista |

### 7.6 O que o painel não faz

| **não aciona comboio nem opera a via** | o CMA cuida do equipamento que informa a operação |
| **não decide sozinho** | entrega fila justificada; a decisão é de quem lê |
| **não mostra dado bruto** | o nível bruto não é persistido |

---

## 8. Papel da análise computacional e da Inteligência Artificial na solução

### 8.1 O que a análise computacional faz

**O CMA não é feito de modelos treinados. É feito de 19 fórmulas, cada uma respondendo uma pergunta**, e **dezesseis delas com capítulo e página no material do curso** **[27]**. A tabela completa, com a origem de cada uma e as três que vêm de fora, está no item 4.7.

O próprio enunciado aponta para isso: nas referências técnicas ele lista **"materiais de regressão linear simples e fundamentos de inteligência artificial"**. A regressão linear simples é exatamente o motor deste projeto.

### 8.2 Por que o projeto não chama isto de inteligência artificial

**Seria impreciso, e a imprecisão enfraqueceria o trabalho.**

O que o CMA faz é **inferência estatística**: ajusta uma reta, testa se a inclinação é diferente de zero, extrapola dentro de um intervalo curto e compara contra um limite que **vem de norma, não dos dados**.

A regressão linear simples é a porta de entrada do aprendizado supervisionado, **mas o modelo não aprende nada**: não tem conjunto de treino, não tem rótulo, não ajusta comportamento com a experiência. **Ele calcula.**

**A diferença que importa:** um modelo de aprendizado descobre a fronteira a partir do dado. **O CMA recebe a fronteira pronta da legislação metrológica [3], da OMM [12] e do guia da FHWA [16].** Trocar essa fronteira por uma aprendida seria substituir uma regra pública e auditável por um número que ninguém fora do time consegue conferir.

### 8.3 Onde a inteligência artificial entra

**Nos cinco blocos tracejados do diagrama. E cada um existe por causa de uma limitação que o projeto declarou:**

| Limitação declarada | O que a IA resolve | Método |
|---|---|---|
| os parâmetros do 4.11 que **dependem de desfecho** · ver a divisão em três grupos no próprio 4.11 | calibrar contra o que foi observado | ajuste sobre o histórico |
| a previsão é **condicional à linearidade** · 4.12 | aprender a forma real da curva de degradação | **regressão múltipla** · F4 Cap 5 |
| o **confundidor é filtrado, não modelado** · 4.12 | incluir frota e condição atmosférica como variáveis e descontar o efeito | **regressão múltipla** · F4 Cap 5 |
| a urgência futura é **uma função declarada do prazo**, não uma probabilidade medida · 6.5 | probabilidade de falha **treinada em intervenções que realmente aconteceram** | **regressão logística** · F4 Cap 6 |
| cada ativo é olhado por **um invariante só** | achar padrões nos agregados que antecedem falha | não supervisionado |

**Duas observações.**

**A regressão logística foi descartada no modelo atual, com motivo:** para definir os cortes do índice, ela **aprenderia a fronteira a partir dos dados**, e a nossa vem da norma metrológica. **Esse motivo não se aplica à probabilidade de falha**, onde a pergunta não é "onde está o limite" e sim "qual a chance de falhar". **Mesma ferramenta, pergunta diferente, e na segunda ela é a ferramenta certa.**

**E os métodos das duas primeiras linhas são regressão múltipla**, que está no Cap 5 da Fase 4 **[27]**. **A evolução para IA não exige aprender nada de fora do curso.**

### 8.4 Onde a inteligência artificial não entra

**Na camada de Decisão. E essa fronteira é deliberada.**

A chave de prioridade é criticidade vezes urgência, e a criticidade é consequência vezes exposição. **A consequência diz que a falha de uma estação meteorológica vale mais que a de um analisador de tráfego.**

**Isso não é padrão em dado. É valor.**

> **A IA pode aprender quando algo vai falhar. Ela não pode aprender que vida importa mais que dinheiro.**

Um modelo treinado em histórico de manutenção aprenderia **o que a operação fez**, não **o que ela deveria fazer**. Se a operação historicamente atendeu primeiro o que dava prejuízo financeiro, o modelo aprenderia isso e reproduziria. **A camada de Decisão é regra escrita justamente para que esse critério fique visível e discutível, em vez de embutido num modelo.**

### 8.5 A afirmação que dá para verificar olhando o diagrama

> **A IA melhora o sistema. Ela não habilita o sistema.**

**Nenhuma seta tracejada é elo da corrente.** Tape o bloco inteiro de machine learning e a cadeia continua fechando, do sensor até a fila ordenada.

#### E por que o diagrama diverge do kickoff neste ponto

**Vale dizer com todas as letras, porque é divergência e não descuido.** O deck de kickoff coloca "machine learning supervisionado e não supervisionado" e "gêmeos digitais simplificados do ativo" **dentro da camada de Modelagem** **[26]**. **O diagrama deste projeto tira os dois de dentro do fluxo e põe ao lado, tracejados.**

**O motivo é de Sprint, não de discordância.** O deck descreve **as cinco camadas de um CMA maduro**, e esta Sprint entrega o que funciona **sem histórico acumulado**. Um modelo supervisionado precisa de rótulo, e o rótulo aqui é a manutenção que de fato aconteceu, que ainda não existe. **Colocar ML dentro do fluxo agora seria desenhar uma camada que não roda.**

**O que o projeto faz em vez disso é o que o próprio deck lista na mesma camada:** "detecção de anomalias **por regras de engenharia**" e "modelos de degradação e séries temporais" **[26]**. São exatamente o z, as faixas e a regressão de tendência dos itens 4 e 6. **A Modelagem do deck está implementada; o que está adiado é a parte dela que depende de dado que o sistema ainda vai gerar**, e o item 9.1 diz em que ordem ela entra.

| Sem calibrar parâmetros | usa os 16 valores declarados do item 4.11 · **roda** |
| Sem aprender a curva | usa a reta e declara a limitação · **roda** |
| Sem modelar confundidor | filtra por classe e por condição · **roda** |
| Sem probabilidade treinada | usa a urgência declarada do item 6.5 · **roda** |
| Sem detecção não supervisionada | usa os invariantes declarados · **roda** |

---

## 9. Plano para a Sprint 2

### 9.1 Funcionalidades a serem desenvolvidas

**Onda 1 · o que roda com o que já existe**

| 1 | **implementar o pipeline em código**, do filtro até a fila | tudo o mais depende disto |
| 2 | **protótipo do painel**, com as três visões do item 7.3 | é a entrega que o kickoff coloca no protótipo |
| 3 | **levar a aceleração para dentro do prazo e da chave** | a fórmula já está escrita no item 4.7 · o que falta é usá-la no cálculo, e não declará-la fora dele, como o item 6.12 item 1 registra hoje |
| 4 | **estudo do limiar da dispersão** | o zero da repetibilidade é parâmetro declarado sem fonte, 4.11 |
| 5 | **conservação de veículos no SAT**, onde a geometria permitir | método publicado **[19]**, hoje fora por exigir estações adjacentes sem acesso intermediário |
| 6 | **tratar a autocorrelação dos resíduos** na estimativa do erro padrão | fecha a ressalva de 4.12 item 11, que hoje torna os p-valores otimistas |

**Onda 2 · conforme o CMA acumula o próprio histórico**

**O CMA gera a própria base.** A partir do dia 31, cada ativo produz **um registro por dia**:

| 9 ativos × 1 mês | ~270 registros |
| 9 ativos × 6 meses | ~1.600 registros |
| 9 ativos × 1 ano | **~3.300 registros** |

| 7 | calibrar contra o observado os **parâmetros declarados do item 4.11 que dependem de desfecho**, e não de cadastro | troca convenção por evidência do próprio corredor · os de cadastro já entram no 3º passo do item 9.2 |
| 8 | **calibrar os três limites transpostos** contra a variabilidade observada de cada invariante | fecha a ressalva de 4.4, a começar pelo SCA, que é a mais frágil |
| 9 | **invariante de visibilidade para o SCA** | fecha a distância entre consequência e índice, declarada em 6.12 item 7 · o limiar de 100 metros já é publicado **[15]** |
| 10 | aprender a forma da curva de degradação | tira a condicionalidade à linearidade |
| 11 | modelar o confundidor em vez de filtrar | recupera dado que hoje é descartado |
| 12 | **probabilidade de falha treinada** em intervenções registradas | dá uma probabilidade medida, que hoje o modelo **não tem**: a urgência futura do item 6.5 é função declarada do prazo, não probabilidade |
| 13 | detecção de anomalia não supervisionada | procura o que ninguém pensou em procurar |

**Honestidade sobre o ritmo:** o histórico **cresce devagar**, e calibrar parâmetro contra desfecho exige ver manutenções acontecerem. **A onda 2 é progressiva e não tem data**, e por isso ela vem depois de uma onda 1 que entrega valor sem depender de acúmulo.

### 9.2 Sequência de implementação

| **1º** | pipeline em código | não depende de nada |
| **2º** | protótipo do painel | do pipeline |
| **3º** | confirmar no documento do equipamento o único parâmetro de cadastro do item 4.11, a **classe de exatidão homologada**, e conferir os **limites normativos** do 4.4, que vêm de norma e por isso não estão entre os dezesseis | é leitura de documento, não mudança de modelo · pode ser cedo · **os parâmetros que dependem de desfecho ficam no item 7 da onda 2** |
| **4º** | aceleração dentro do prazo e da chave, limiar de dispersão e autocorrelação · itens 3, 4 e 6 do 9.1 | fecha as três ressalvas estatísticas mais incômodas |
| **5º** | calibração dos limites transpostos e invariante de visibilidade · itens 8 e 9 do 9.1 | **depende de histórico do próprio corredor**, por isso não está na onda 1 |
| **6º** | conservação de veículos | do pipeline e da geometria do trecho |
| **7º** | blocos de aprendizado, um a um | do histórico acumulado |

**A lógica da ordem: primeiro o que roda com o que já existe, depois o que precisa do sistema em operação por um tempo.**

### 9.3 Tecnologias escolhidas

| Tecnologia | Para quê | Onde foi estudada |
|---|---|---|
| **Python** | o pipeline inteiro | Fases 1 a 4 **[27]** |
| **numpy** | vetores, matrizes, a distribuição por faixa | **F3, Cap 5** |
| **pandas** | agregação diária e manipulação das séries | **F4, Cap 2** |
| **scipy** e **statsmodels** | a regressão com erro padrão, estatística t e p-valor | **F4, Cap 5** |
| **matplotlib** | gráficos de tendência | projeto da Fase 3 |
| **scikit-learn** | a ponte para a onda 2 | **F4, Cap 5** |
| **Streamlit** | o painel | escolha nova, justificada abaixo |


**Uma distinção que o projeto declara:** o que o modelo descarta é **otimização numérica**, porque os mínimos quadrados têm solução fechada. **A biblioteca não está descartada:** o `scipy.stats` entrega o p-valor da distribuição t do teste de significância, e a conta continua sendo a do material.

**Por que Streamlit.** O painel **não pode ser em terminal**, porque o enunciado pede visualização de localização, e localização é mapa. Entre as opções de interface, **Streamlit é a que exige menos fora do que já se sabe**: é Python puro, sem HTML e sem JavaScript, e transforma um script no mesmo estilo dos projetos das Fases numa página com gráfico, tabela e mapa.

**Descartadas, com motivo:** Dash exige entender estrutura web e callbacks; página estática não dá a interatividade que comparar ativos e filtrar trecho exige.

**Declarado como proposta, não compromisso.**

### 9.4 O que a Sprint 2 não vai fazer, e por quê

| **substituir a fronteira normativa por fronteira aprendida** | a fronteira pública é auditável; a aprendida não |
| **levar IA para a camada de Decisão** | criticidade é valor, não padrão em dado |
| **usar número sem dizer de onde ele vem** | toda lei, norma, guia técnico e literatura aparece citada no ponto de uso, e a lista do item 10 fecha a rastreabilidade |

---

## 10. Fontes consultadas

> **A natureza de cada fonte está declarada**, porque o projeto não equipara lei com recomendação técnica. Todas acessadas entre 25 e 29/11/2026.

### Regulação e metrologia legal brasileira

**[1]** Resolução ANTT nº 6.000, de 01/12/2022, Capítulo VII, arts. 170 e 180. *Norma infralegal federal.*
https://anttlegis.antt.gov.br/action/ActionDatalegis.php?acao=abrirTextoAto&numeroAto=00006000&valorAno=2022&tipo=RES
Sistemas obrigatórios de controle e monitoração; transmissão em tempo real ao CCO; papel do CCO no sensoriamento meteorológico; uso de radar e satélite.
**Ressalva declarada:** o endereço do ANTTlegis é gerado por formulário e **devolve "URL inválida" quando acessado diretamente**, o que impede conferência automática. **O ato é citado pelo número, pelo capítulo e pelos artigos**, que é a forma de citar norma, e a consulta se faz pela busca do próprio ANTTlegis. **Os artigos 170 e 180 não foram reconferidos nesta revisão.**

**[2]** Vocabulário Internacional de Termos de Metrologia Legal, anexo à **Portaria Inmetro nº 150, de 29/03/2016**, item 0.05. *Ato normativo brasileiro.*
https://www.gov.br/cdtn/pt-br/centrais-de-conteudo/documentos-cgcre-abnt-nbr-iso-iec-17025/doq-cgcre-027
https://focusmetrologia.com/2018/08/06/viml-termos-fundamentais/
Definição de EMA como valor extremo do erro **admitido**; nota de que o termo "tolerância" não deve ser utilizado para designar EMA.

**[3]** Regulamentação técnica metrológica de pesagem de veículos em movimento, revisada e consolidada. Congresso Brasileiro de Metrologia, 2023. *Trabalho técnico sobre ato normativo.*
https://metrologia2023.org.br/wp-content/uploads/2023/11/303643_regulamentacao-tecnica-metrologica-de-pesagem-de-veiculos-em-movimento-revisada-e-consolidada.pdf
**É esta a fonte dos números 8% e 16%**, e ela traz a tabela completa: erros de **4%, 6% e 8%** para aprovação de modelo e verificações, e **8%, 12% e 16%** para supervisão metrológica, conforme a classe de exatidão **A, B ou C**. Traz também a obrigatoriedade do **controle metrológico legal**: aprovação de modelo, verificações e supervisão.

**Ressalva declarada:** o **status da Portaria Inmetro 19/2022 aparece como "Revisto"** na base do Inmetro e o PDF oficial dela não ficou acessível, então **a tabela de erros foi lida no trabalho técnico que a consolida, e não no ato original**. Conferir no ato vigente é pendência declarada.

**Sobre a contestação de autos:** esta fonte sustenta a obrigatoriedade do controle metrológico e o risco de autuação indevida com margem de erro maior. **Ela não discute contestação judicial de auto de infração**, e o item 3.1.5 declara essa inferência como sendo do projeto.

**[4]** **ABNT NBR 5462:1994**, Confiabilidade e mantenabilidade: terminologia. *Norma brasileira, sem link.*
Define **manutenção corretiva** como a efetuada após a ocorrência de uma pane, destinada a recolocar o item em condições de executar a função requerida, e **manutenção preventiva** como a efetuada em intervalos predeterminados ou de acordo com critérios prescritos, destinada a reduzir a probabilidade de falha ou a degradação do funcionamento.

**Por que esta fonte não tem URL.** A NBR 5462 é **norma paga da ABNT**, e não existe cópia oficial aberta. Reproduções em blogs e em sites de compartilhamento **não são a norma** e não servem como referência. **Norma de acesso restrito se cita pelo número e pelo verbete, como se faz em trabalho acadêmico**, e é o que é feito aqui. **As definições no item 3.1.6 são paráfrase do sentido, e não transcrição.**

**[5]** **ABNT NBR 5462:1994**, verbete de **manutenção controlada**. *Norma brasileira, sem link.*
A norma trata a preditiva sob o nome de **manutenção controlada por condição**, caracterizada pela aplicação sistemática de técnicas de análise com **meios de supervisão centralizados ou de amostragem**.

**Ressalva declarada, e ela é importante.** O texto exato do verbete **não foi conferido em cópia oficial da ABNT** nesta pesquisa, apenas em reproduções secundárias. **A afirmação de que a norma chama a preditiva de manutenção controlada é sustentada; a citação literal entre aspas não é.** Conferir na norma antes de usar o trecho entre aspas numa apresentação.

**[31]** Resolução CONTRAN nº 882/2021, art. 50. *Norma infralegal federal.*
https://www.legisweb.com.br/legislacao/?id=425133
https://prologapp.com/blog/multa-por-excesso-de-peso/
Tolerância de 5% sobre PBT e PBTC e de 12,5% sobre o limite de peso por eixo.

**[29]** INMETRO. Aprovação de modelo de novo sistema de pesagem automático para rodovias brasileiras, Portaria nº 402/2024. *Comunicação oficial de órgão federal.*
https://www.gov.br/inmetro/pt-br/centrais-de-conteudo/noticias/inmetro-publica-aprovacao-de-modelo-de-novo-sistema-de-pesagem-automatico-para-rodovias-brasileiras
HS-WIM pesando 100% dos veículos, 24h por dia; aval da ANTT.

### Obrigação contratual e regulatória

**[35]** ANTT. Estudo Internacional de Contratos de Concessão de Rodovias, e Contrato de Concessão, Edital nº 01/2021, Parte VII. *Documentos de agência reguladora.*
https://portal.antt.gov.br/documents/363688/389038/Estudo+Internacional+de+Contratos+de+Concess%C3%A3o+de+Rodovias.pdf
https://portal.antt.gov.br/documents/359170/abf5ab13-7964-a23b-03a5-6317dd73df96
Conceito e definição contratual de Parâmetros de Desempenho.

**[36]** ANTT. Anexo 5, Desconto de Reequilíbrio. *Documento contratual de agência reguladora.*
https://www.gov.br/antt/pt-br/assuntos/rodovias/concessionarias/lista-de-concessoes/ecovias-capixaba/documentos-de-gestao/contrato-e-anexos/contrato-e-aditivos/desconto-de-reequilibrio.pdf
Desconto aplicado à Tarifa Básica de Pedágio; não constitui penalidade.

**[37]** Resolução ANTT nº 6.053, de 31/10/2024. *Norma infralegal federal.*
https://www.legisweb.com.br/legislacao/?id=498568
Multa moratória por parâmetro de desempenho de manutenção; multa específica por parâmetro de serviço operacional.

**[38]** ANTT. Programa de Exploração da Rodovia, BR-393/RJ. *Documento de agência reguladora.*
https://antt.gov.br/documents/359170/f5a24e1c-4b78-7cd7-64f2-b0acbe654f91
Exigência de monitorar o desempenho dos equipamentos quanto a disponibilidade e utilização.

### HS WIM

**[6]** FHWA. Weigh-in-Motion Pocket Guide, Part 1. *Guia técnico de agência federal estrangeira.*
https://www.fhwa.dot.gov/policyinformation/knowledgecenter/wim_guide/wim_guidebook_part1_070918_(508_compliant).pdf
Sensor de quartzo quase sem manutenção, calibração a cada 12 a 18 meses por causa da deriva.

**[7]** ISWIM. Practitioners' Guides: Calibration of WIM Systems, 2024. *Guia de associação técnica internacional.*
https://www.is-wim.net/wp-content/uploads/2024/06/ISWIM_WIM-Calibration_web_pages_2024.pdf
Frequências de calibração por tipo de sensor.

**[8]** Zhao, J., Lu, M. e Cachim, P. **Advances in self-sensing asphalt-based weigh-in-motion sensor technology: materials, manufacturing, and signal acquisition.** Measurement Science and Technology, vol. 37, nº 33, art. 332001, 2026. *Artigo revisado por pares.*
https://iopscience.iop.org/article/10.1088/1361-6501/ae80e8 · DOI 10.1088/1361-6501/ae80e8
Quartzo afetado pela irregularidade da pista; necessidade de calibração semestral.
**Duas ressalvas declaradas.** O IOP **bloqueia acesso automático**, então a verificação foi feita pelo DOI e pelos registros de citação, que confirmam autoria, periódico, volume e artigo. E **é artigo de revisão**, logo o número da calibração é **de segunda mão dentro dele**, como acontece na fonte 9.

**[9]** Analysis of Stability and Variability in Sensor Readings from a Vehicle Weigh-in-Motion Station. Sensors (MDPI). *Artigo revisado por pares.*
https://doi.org/10.3390/s24248178
Recomendação de calibração ao menos anual para quartzo; profundidade de sulco do pavimento como fator.
**Ressalva declarada:** o "ao menos anual para quartzo" o artigo **atribui a um estudo anterior**, e a estação que ele próprio analisa usa sensores de **extensometria**, concluindo que um intervalo fixo de 12 meses não se justifica. **Isso não enfraquece o uso que o projeto faz dela, e sim reforça:** é mais uma voz divergente na frequência de calibração, que é exatamente o achado do item 3.1.3.

**[10]** FHWA. **Traffic Monitoring Guide, edição 2013**, Apêndice F: Compendium of Equipment Calibration Procedures. *Guia técnico de agência federal estrangeira.*
https://www.fhwa.dot.gov/policyinformation/tmguide/tmg_2013/compendium-equipment-calibration.cfm
Calibração baseada no peso do eixo direcional de caminhão de classe pesada; auto-calibração ajustando o eixo dianteiro para uma **faixa** de referência, e não para um valor fixo.
**Duas ressalvas declaradas.** A página **está instável e devolveu erro de servidor** em nova tentativa, e **a edição de 2013 foi substituída pela de 2022**, que neste README é a fonte 44. **O caso específico do DOT de Nova York não foi reconfirmado**, e por isso o item 4.1 cita a faixa sem atribuir o número a um estado. **O ponto que esta fonte sustenta, e que é o que o projeto usa, é que a prática de calibração se apoia no eixo direcional**, e isso é confirmado de forma independente pela fonte 11.

**[11]** Kentucky Transportation Center. WIM Data Collection and Analysis, KTC-12-05. *Relatório de pesquisa de centro universitário.*
https://uknowledge.uky.edu/cgi/viewcontent.cgi?article=1308&context=ktc_researchreports
A rotina de auto-calibração **monitora a consistência do peso do eixo dianteiro** do veículo-alvo.
**Ressalva declarada:** o link falhou em nova tentativa e **o critério numérico de 10% contra o peso estático não foi reconfirmado**. O README passa a citar esta fonte **apenas para o monitoramento do eixo dianteiro**, que é o que o projeto usa, e não para o número.

**[43]** Long-Term Assessment of the Properties of Load Sensors Applied in Weigh-in-Motion Systems. Sensors (MDPI). *Artigo revisado por pares.*
https://doi.org/10.3390/s25082421
Proposta de combinar checagens contínuas, manutenção e calibração no intervalo entre verificações oficiais.

### SCA, estação meteorológica

**[12]** World Meteorological Organization. **Guide to Instruments and Methods of Observation, WMO-No. 8**. *Norma técnica internacional.* **Dois volumes, e cada um sustenta uma parte diferente do modelo do SCA.**

**Volume I, Measurement of Meteorological Variables, Capítulo 1, Anexo 1.A** · "Operational measurement uncertainty requirements and instrument performance requirements"
https://amc.namem.gov.mn/wp-content/uploads/WMO/1.%208_I-2023_en.pdf
É a tabela que dá, por variável, a **incerteza requerida** e a **incerteza alcançável**, além do tempo de média. Para temperatura do ar: resolução de 0,1 K, **incerteza requerida de 0,1 K** na faixa normal de operação, **incerteza alcançável de 0,2 K** e tempo de média de 1 minuto. O próprio Anexo define a coluna de alcançável como **o desempenho do sensor sob exposição nominal e recomendada que se consegue na prática operacional**, e registra que **a alcançável em muitos casos não atende à requerida**.

**Volume III, Observing Systems, Capítulo 1, seção 1.5, Quality Control** · medições em estações meteorológicas automáticas
https://amc.namem.gov.mn/wp-content/uploads/WMO/1.%208_III-2023_en.pdf
Traz as verificações de consistência, entre elas a de **"minimum required variability of instantaneous values"**, descrita como a verificação de que **o instrumento ainda está reagindo às mudanças atmosféricas**. É a base do sinalizador de travamento.

**Atenção ao endereço:** o PDF do capítulo de estações automáticas da edição de 2008 **não traz nem a tabela de incertezas nem a verificação de variabilidade mínima**, que estão nos documentos apontados acima.

**[13]** INMET, Instituto Nacional de Meteorologia. *Rede pública federal brasileira.*
https://portal.inmet.gov.br/sobre-meteorologia
https://portal.inmet.gov.br/noticias/saiba-como-acessar-os-dados-meteorol%C3%B3gicos-dispon%C3%ADveis-no-site-do-inmet
https://portal.inmet.gov.br/servicos/esta%C3%A7%C3%B5es-autom%C3%A1ticas
O INMET **administra mais de 700 estações meteorológicas** distribuídas pelo território nacional, e **as automáticas captam dados a cada hora**. Os dados coletados **são públicos e podem ser acessados gratuitamente e em tempo real** pelo portal, com os últimos 90 dias disponíveis para as automáticas e catálogo de estações baixável em CSV.

**Ressalva que o próprio INMET publica, e que o projeto precisa declarar:** os **dados das estações automáticas são brutos e não passam por processo de consistência**. Isso importa para o teste espacial do SCA: a referência externa é independente, **mas não é validada**, e um erro na estação do INMET aparece como divergência da nossa. **Mitigação: usar mais de uma estação de referência e a mediana entre elas.**

**Ressalva declarada:** o portal **não afirma conformidade com as normas da OMM**, e por isso o README não atribui isso a ele.

**[14]** Relação entre temperatura e ponto de orvalho na formação de neblina. *Fonte operacional de aviação, não norma e não literatura científica.*
https://www.aopa.org/news-and-media/all-news/2021/march/flight-training-magazine/weather-fog-talk
A fonte diz que **a neblina se torna provável quando a temperatura está a cerca de 2 °C do ponto de orvalho**.
**Ressalva declarada:** dizer que a neblina "raramente se forma" com diferença maior que 2 °C **seria inferência do projeto, e não o que a fonte afirma**, e por isso o texto usa a formulação da própria fonte. **É a fonte mais fraca desta lista**, e o sinalizador de incoerência de neblina é alerta de diagnóstico, nunca índice.

**[15]** Agência SP. Estações meteorológicas reforçam segurança nas rodovias concedidas do estado de SP. *Comunicação oficial de governo estadual.*
https://www.agenciasp.sp.gov.br/estacoes-meteorologicas-reforcam-seguranca-nas-rodovias-concedidas-do-estado-de-sp/
Visibilidade abaixo de 100 metros aciona a operação comboio; chuva acima de 100 mm **pode** determinar o fechamento da rodovia.
**Ressalva de escopo, declarada:** o relato é **de uma concessionária específica, no Sistema Anchieta-Imigrantes**, e **não é regra geral das rodovias brasileiras**. O projeto usa o número como **exemplo real de limiar operacional que dispara ação**, que é o que sustenta a consequência do SCA, e não como norma nacional.

### SAT, analisador de tráfego

**[16]** FHWA. **Traffic Monitoring: A Guidebook**, capítulo 5, Quality Control / Quality Assurance. FHWA-WFL/TD-10-002. *Guia técnico de agência federal estrangeira.*
https://www.fhwa.dot.gov/clas/ctip/traffic_monitoring_guidebook/ch_5.aspx
Tolerâncias de controle de qualidade por tipo de equipamento: **± 10% para contagem de classificador veicular**, ± 2% para contagem permanente por laço indutivo, ± 10% para portátil e ± 15% para peso bruto de WIM.

**[46]** Governance Docs. **Asset Register: 12 Essential Fields for ISO 55001 Decisions.** *Literatura técnica de gestão de ativos.*
https://governancedocs.com/asset-register/
A ISO 55001 **não prescreve campos para o registro de ativos: ela prescreve as decisões que o registro precisa sustentar.** É o princípio que organiza o cadastro do item 3.2.1, montado de trás para frente, da decisão para o dado.

**[45]** WMO / Zahumenský, I. **Guidelines on Quality Control Procedures for Data from Automatic Weather Stations.** *Diretriz técnica internacional.*
https://silo.tips/download/guidelines-on-quality-control-procedures-for-data-from-automatic-weather-station
Descreve a **verificação de consistência temporal** como destinada a detectar **saltos irreais nos valores ou "banda morta" causada por sensores bloqueados**, com a verificação de **variabilidade mínima dos valores instantâneos** sendo um teste de persistência. **É a origem da expressão "banda morta por sensor bloqueado"** usada no item 3.1.2, e o WMO-No. 8 é documento distinto deste.

**[44]** FHWA. **Traffic Monitoring Guide**, 2022. FHWA-PL-022-026. *Guia técnico de agência federal estrangeira.*
https://www.fhwa.dot.gov/policyinformation/tmguide/tmg_2022/traffic-data-collection.cfm
Combinação de laços indutivos com sensores de eixo ou placa de assinatura magnética melhora a qualidade da classificação veicular; classificação por comprimento em certas tecnologias.

**[17]** **Lee, H. e Coifman, B. Quantifying Loop Detector Sensitivity and Correcting Detection Problems on Freeways.** Journal of Transportation Engineering, ASCE, 2012. *Artigo revisado por pares.* Relatório Caltrans dos mesmos autores, com texto completo aberto:
https://rosap.ntl.bts.gov/view/dot/27564/dot_27564_DS1.pdf
**É a fonte do diagnóstico do SAT.** Apresenta **o teste da mediana diária do tempo de ocupação como medida de desempenho de laço simples**, calculando a mediana ao longo de um dia. O resultado serve para **corrigir o tempo de ocupação por ajuste inadequado de sensibilidade** e para **disparar alarme que despacha um técnico** para ajustar a sensibilidade do hardware, e **plotar a mediana diária ao longo de meses mostra como o desempenho do detector evolui**.

**Ressalva de atribuição, e ela é importante.** O método da mediana diária **não é do relatório de Nihan, Wang e Cheevarunothai** sobre sensibilidade de laço duplo, que compara a diferença de tempo de ocupação entre os laços M e S e o histograma de comprimentos. **O método existe e é publicado, por outros autores.** A fonte 17a abaixo entra no projeto apenas pelo que ela de fato sustenta.

**[17a]** Cheevarunothai, Wang e Nihan. **Identification and Correction of Dual-Loop Sensitivity Problems**, e o relatório TransNow / WSDOT que o origina. *Artigo revisado por pares e relatório de pesquisa.*
https://www.wsdot.wa.gov/research/reports/fullreports/647.1.pdf
https://rosap.ntl.bts.gov/view/dot/38617/dot_38617_DS1.pdf
**Sustenta o modo de falha, não o método.** Dados de laço sofrem de **não detecções e de tempo de ocupação errado** por **ajuste incorreto de nível de sensibilidade nas placas de laço**.

**[18]** Vehicle Level Evaluation of Loop Detectors and the Remote Traffic Microwave Sensor. Ohio State University. *Artigo revisado por pares.*
https://ceg.osu.edu/sites/default/files/2022-06/eval-veh-lvl.pdf
Em dois dos cinco sensores testados, os erros de contagem a mais praticamente equilibraram os de contagem a menos; a agregação permite que erros de omissão cancelem erros de comissão. **Escopo declarado: observação sobre sensores específicos, não lei geral.**

**[19]** Vanajakshi & Rilett. Loop Detector Data Diagnostics Based on Conservation-of-Vehicles Principle. Transportation Research Record, 2004. *Artigo revisado por pares.* Com aplicação em órgão público: Oregon DOT, Automated Identification of Traffic Detector Malfunctions, SPR 837.
https://www.researchgate.net/publication/239438869_Loop_Detector_Data_Diagnostics_Based_on_Conservation-of-Vehicles_Principle
https://www.oregon.gov/odot/Programs/ResearchDocuments/SPR837DetectorMalfunctionFinalReport.pdf
https://www.osti.gov/servlets/purl/1525956
Algoritmos para diagnosticar cada tipo de defeito pela inspeção de medições agregadas do sensor.
**Ressalva de atribuição, declarada:** a afirmação de que **o laço é propenso a contagens erradas mesmo corretamente instalado e ajustado** vem de outro trabalho da mesma linha de pesquisa, e **não do relatório do Oregon DOT**. O README cita essa frase a partir do conjunto desta linha, não de um documento único.

### Criticidade, risco e priorização

**[20]** ISO 55000 e ISO 55001, definição de ativo crítico e decisão baseada em condição. *Norma internacional, via prática recomendada de associação setorial e glossário técnico.*
https://www.apta.com/wp-content/uploads/APTA-SUDS-TAM-RP-010-21.pdf
https://theiam.org/knowledge-library/glossary/
https://inspenet.com/en/articulo/iso-55001-2024-and-asset-management-keys/
Ativo crítico é aquele com potencial de impactar significativamente o alcance dos objetivos da organização, e pode ser crítico quanto à segurança, ao meio ambiente ou ao desempenho; priorização baseada em criticidade, probabilidade e custo de falha; uso intensivo de dados em tempo real.
**Precisão declarada:** a prática recomendada da APTA define **risco** como consequência × probabilidade, **não criticidade**. Neste projeto a criticidade é consequência × exposição e entra na chave multiplicada pela urgência, o que **preserva a forma da fórmula da literatura mas não usa os mesmos nomes**. O mapeamento está escrito no item 6.6.

**[21]** Risk Assessment of Terrestrial Transportation Infrastructures Exposed to Extreme Events. Infrastructures (MDPI), 2021. *Artigo revisado por pares.*
https://www.mdpi.com/2412-3811/6/11/163
A probabilidade anual de um ativo ser atingido depende do volume diário médio esperado, da proporção de veículos pesados e das características da via onde o ativo está localizado.
**Ressalva de escopo, declarada:** o trecho usado trata de **pilar de ponte atingido por veículo pesado**, e não de ativo rodoviário em geral, e **não fala de neblina**. O projeto retira dela o **princípio** de quais variáveis compõem a exposição, e a aplicação aos três ativos é construção do projeto, como o item 6.4 declara.

**[22]** FMEA e Risk Priority Number. *Literatura técnica de engenharia de manutenção.* **Duas fontes, cada uma sustentando uma parte.**
https://www.manwinwin.com/asset-criticality-analysis-a-technical-guide-for-maintenance-managers/ · RPN como **produto de Severidade, Ocorrência e Detecção**
https://sismetro.com/guia/como-fazer-fmea-na-manutencao/ · **o número ordena a lista mas não deve ser o único critério**
**Ressalva declarada:** cada uma das duas fontes sustenta uma afirmação, e **a ressalva sobre não ser critério único está só na segunda**. Nenhuma das duas trata de redundância; o raciocínio sobre redundância no item 6.11 é **construção do projeto**.

**[39]** Curva P-F e intervalo de detecção de falhas. *Literatura técnica de confiabilidade.*
https://centralsigma.com.br/blog/curva-p-f-e-o-intervalo-de-deteccao-de-falhas-uma-abordagem-2
https://tractian.com/en/glossary/p-f-curve-potential-failure-curve
https://www.abecom.com.br/curva-pf/
Do ponto P, onde a falha potencial se torna detectável, ao ponto F, onde a falha se torna funcional; o intervalo P-F como janela de intervenção; definições de falha potencial e funcional; intervalo de inspeção menor que o intervalo P-F.

**[40]** Reliabilityweb. The Elusive P-F Curve. *Artigo técnico de setor.*
https://reliabilityweb.com/articles/entry/the_elusive_p-f_curve
Indicador único que acompanhe fielmente a curva é raro; a curva de resistência raramente está disponível; o fenômeno costuma ser multidimensional.

**[41]** Reliabilityweb. Prevent or Predict, entrevista com Fabrice Brion. *Entrevista técnica de setor.*
https://reliabilityweb.com/en/reliability-tv/predictive-maintenance-2673900784
Boa parte das falhas é aleatória; o monitoramento periódico baseado na curva P-F é estratégia falha; defesa do monitoramento contínuo.

**[42]** ReliaMag. What Is a P-F Curve? *Artigo técnico de setor.*
https://reliamag.com/topics/articles/what-is-a-p-f-curve
Sistemas de monitoramento contínuo mudam fundamentalmente o jogo em relação à inspeção por rota; erro de definir intervalos de inspeção por conveniência em vez de pelo intervalo P-F real.

### Consequência da falha

**[30]** Excesso de peso: física do veículo e falha térmica de freio. *Imprensa técnica do setor.*
https://omecanico.com.br/excesso-de-carga-em-caminhoes-reduz-vida-util-e-aumenta-risco-de-acidentes/
https://blogaragem.com.br/voce-conhece-o-sistema-de-freio-de-seu-caminhao/
Carga excedente altera o centro de gravidade, aumenta a distância de frenagem e eleva o risco de tombamento; sobrecarga eleva a probabilidade de falha mecânica; o freio falha por calor, e a distância de frenagem cresce com o peso.
**Natureza declarada:** sustenta o mecanismo físico, que é consensual. Para número, exigiria estudo de engenharia de tráfego.

**[23]** FHWA. 2019 Road Weather Management Performance Measures Update, capítulo 2. *Agência federal estrangeira.*
https://ops.fhwa.dot.gov/publications/fhwahop19089/ch2.htm
Apenas 3% dos acidentes relacionados ao clima ocorrem em neblina.

**[24]** Dados da FHWA sobre baixa visibilidade, citados em fonte secundária. *Fonte secundária, sinalizada.*
https://arashlaw.com/does-fog-cause-car-accidents/
Condições de baixa visibilidade responderam por 4% dos acidentes ligados ao clima e 13% das mortes resultantes.
**Confirmar na fonte primária da FHWA é pendência declarada do projeto.**

**[25]** PRF. Dados Abertos. *Base pública federal brasileira.*
https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos/dados-abertos-da-prf
Base pública de acidentes, publicada por ocorrência e por pessoa, com download por ano.
**Duas ressalvas declaradas.** O projeto **não cita número calculado por terceiro como autoridade**: as análises independentes dessa base levantadas na pesquisa são trabalhos de estudante, e por isso **nenhum número delas entra neste README**. **E o recorte por condição meteorológica não foi reconfirmado campo a campo nesta revisão**, então o README usa esta fonte apenas para afirmar que **o dado brasileiro de acidentes é público e verificável**, e não para sustentar número. **Os percentuais de neblina no texto vêm das fontes 23 e 24, que são da FHWA.**


### Rede de comunicação

**[32]** Toward Realistic Wi-Fi Fault Diagnosis: A Multi-Modal Benchmark. *Artigo acadêmico.*
https://arxiv.org/pdf/2605.22008
Queda de nó, degradação da qualidade do enlace, perda de pacotes, vazão instável, sobrecarga e congestionamento de fila.

**[33]** Frota&Cia. 4G garante abrangência de dados nas rodovias. *Imprensa técnica do setor.*
https://frotacia.com.br/4g-garante-abrangencia-de-dados-nas-rodovias-e-5g-vai-no-detalhe/
Substituição de fibra por 4G em 630 km pelo alto índice de manutenção e risco de rompimentos; redundância em todos os níveis.

**[34]** RADIUS: Detecting Anomalous Link Quality Degradation in WSN. *Artigo acadêmico.*
https://arxiv.org/pdf/1701.00963
Pela natureza estocástica dos indicadores de qualidade do enlace, é difícil distinguir degradação real de variação aleatória normal.

### Parque de equipamentos

**[28]** TI Inside. Tecnologia invisível nas rodovias ganha papel crítico em operação e receita. *Imprensa técnica do setor.*
https://tiinside.com.br/09/04/2026/tecnologia-invisivel-nas-rodovias-ganha-papel-critico-em-operacao-e-receita-na-tamoios/
Concessionária de 118 km com fibra em toda a extensão, WiFi distribuído, estações meteorológicas e mais de 1.400 câmeras alimentando o CCO.

### Material do projeto e do curso

**[26]** Motiva / FIAP. Apresentação de kickoff do Enterprise Challenge 2026.2, 21 slides.
Descrição do parque de equipamentos, a frase sobre alarme técnico e prioridade real de atendimento, e a definição de cada ativo nas palavras da própria empresa.

**[27]** Material didático FIAP, Ciência da Computação, Fases 1 a 4.
Sustenta **dezesseis das dezenove** fórmulas do modelo, cada uma com fase, capítulo e seção ou página, conforme a tabela do item 4.7. Os eixos principais: decomposição do erro de predição em viés, variância e erro irredutível (**F3 Cap 7**); mínimos quadrados, erro padrão, teste t, R² e análise de resíduos (**F4 Cap 5**); expansão de Taylor de 1ª ordem e concavidade (**F4 Cap 4**); vetores e matrizes (**F3 Cap 5**); agregação de séries (**F4 Cap 2**); regressão logística (**F4 Cap 6**).


---

## Apêndice · Demais fontes consultadas

> **O enunciado pede que se citem todas as fontes consultadas.** A lista principal acima traz as que **sustentam um número, uma definição ou uma decisão** presentes neste documento. Este apêndice traz **as outras 76**, consultadas durante a pesquisa e que **não sustentam afirmação no corpo do README**.
>
> **Por que elas existem.** Boa parte serviu para **estudar equipamentos que ficaram fora do escopo** ou para **descartar caminho**: a indutância do laço como invariante do SAT, a divergência contra radar e satélite como invariante do SCA, a base de disponibilidade da ARTESP como fonte de dados reais. **Descarte com fonte é trabalho, e por isso está registrado.**
>
> **Formato enxuto, só código, título e endereço.** Todas acessadas entre 25 e 29/11/2026.

### A · Parque de equipamentos e modos de falha

**[F1]** ANTT. Programa de Exploração da Rodovia, Anexo 2, concessão Ecoponte. https://www.gov.br/antt/pt-br/assuntos/rodovias/concessionarias/lista-de-concessoes/ecoponte/documentos-de-gestao/contrato-e-anexos/anexos-do-contrato/per-atualizado
**[F2]** MQ Segurança Eletrônica. Manutenção preventiva no CFTV: periodicidade, checklist e métricas. https://mqsegurancaeletronica.com.br/manutencao-preventiva-no-cftv-periodicidade-checklist-e-metricas/
**[F3]** Sectronic Sistemas. Manutenção preventiva de câmeras. https://sectronicsistemas.com.br/cftv/manutencao-preventiva-de-cameras/
**[F4]** Barrasystem. Manutenção de câmeras CFTV. https://www.barrasystem.com.br/blog/categorias/artigos/manutencao-de-cameras-cftv-para-seguranca-sempre-eficaz
**[F5]** GDOT. Minimum Specifications for Dynamic Message Signs, Seção 631. https://www.dot.ga.gov/PartnerSmart/Materials/Documents/qplproducts/631_DynamicMessageSigns.pdf
**[F6]** CET-SP. Especificação do Sistema PMV. https://www.cetsp.com.br/media/597322/pgtpmv_r3_1_14nov17.pdf
**[F7]** North Dakota DOT. DMS Maintenance and Testing Procedures. https://dot.nd.gov/sites/www/files/documents/travel-safety/DMS-MaintenanceAndTestingProcedures.pdf
**[F8]** Daktronics. Manual de sistema de painéis de trânsito. https://www.daktronics.com/web-documents/manuals/generic%20vx-242x%20gen%20ii%20system%20series%20manual.pdf
**[F9]** Optraffic. How to Detect and Fix Pixel Faults in LED Variable Message Signs. https://optraffic.com/blog/pixel-faults-led-variable-message-signs/
**[F10]** ABC Mais. BR-116: painel de LED sofreu vandalismo antes de entrar em operação. https://www.abcmais.com/transito/br-116/br-116-painel-gigante-de-led-na-scharlau-ja-sofreu-vandalismo-e-furto-antes-mesmo-te-entrar-em-funcionamento/
**[F11]** CET-SP. Boletim Técnico 57: Painéis de Mensagens Variáveis. https://www.cetsp.com.br/media/386976/bt057.pdf
**[F12]** Tectraffic. TF-2000 Call Box. http://tectraffic.com.br/produtos/comunicacao/
**[F13]** J&R Technology. Solar Powered Highway Emergency Telephone. https://jrtele.en.made-in-china.com/product/eyTnzRtKCqkO/China-Roadside-Emergency-Call-Box-with-Solar-Panel-Solar-Powered-Highway-Emergency-Telephone-Pillar.html
**[F14]** Security Industry Association. Call Boxes in a Mobile Age. https://www.securityindustry.org/2020/11/10/emergency-call-boxes-in-a-mobile-age/
**[F15]** TS&L. Roadside Blue Light Emergency Call Boxes. https://www.tsandl.us/safety-and-emergency/blue-light-call-box
**[F16]** ANTT. Minuta de Atestado de Capacidade Técnica e Operacional. https://anexosportal.datalegis.net/arquivos/1908960.pdf
**[F17]** Clube dos Técnicos. Laço Indutivo: aplicações e funcionamento. https://clubedostecnicos.com.br/principais-aplicacoes-do-laco-indutivo/
**[F18]** Virtuall Solutions. Central de Laço Indutivo 2 Canais. https://virtuallsolutions.com.br/product.asp?k=P5B385qQpax12E3F55lCnEz35opK3H36Cndp6NA15hFi
**[F19]** Contagem de eixos de veículos com sensores indutivos (dissertação). https://livros01.livrosgratis.com.br/cp081123.pdf
**[F20]** Akva. Semáforo inteligente e sensor de tráfego. https://akva.com.br/blog/semaforo-inteligente-sensor-trafego-mobilidade-iot
**[F21]** arXiv. Radar-Camera Fused Multi-Object Tracking. https://arxiv.org/pdf/2510.20794
**[F22]** MnDOT. Systems Engineering Analysis for Road Weather Information System. https://www.dot.state.mn.us/its/projects/2016-2020/cavreadiness/rwis-con-ops.pdf
**[F23]** Western States Forum. A Tale of Two RWISs. https://www.westernstatesforum.org/Documents/A%20Tale%20of%20Two%20RWISs_Ken%20Beals_Final.pdf
**[F24]** PLOS ONE. Mobile road weather sensor calibration by sensor fusion and linear mixed models. https://journals.plos.org/plosone/article?id=10.1371%2Fjournal.pone.0211702
**[F25]** Western Transportation Institute. Evaluating the Accuracy of RWIS Sensors. https://westerntransportationinstitute.org/wp-content/uploads/2016/08/426218_Final_Report.pdf
**[F26]** SHRP-H-350. Road Weather Information Systems, Volume 1. https://onlinepubs.trb.org/onlinepubs/shrp/shrp-h-350.pdf
**[F27]** IBL. Free Flow: desafios para implantação de pedágio de fluxo livre no Brasil. https://ibl.org.br/wp-content/uploads/2021/05/1Free-Flow-Desafios-para-Implantacao-de-Pedagio-de-Fluxo-Livre-no-Brasil-IBL.pdf
**[F28]** Sem Parar. ANTT regulamenta o pedágio Free Flow. https://blog.semparar.com.br/antt-regulamenta-o-pedagio-free-flow/
**[F29]** Moura. Pedágio free flow: o que é e como funciona. https://www.moura.com.br/blog/pedagio-free-flow
**[F30]** Blog Pedágio Eletrônico. O que é Free Flow. https://blog.pedagioeletronico.com.br/free-flow/
**[F31]** Cescon Barrieu. ANTT regulamenta o sistema free flow, Resolução ANTT nº 6.079/2026. https://cesconbarrieu.com.br/antt-regulamenta-o-sistema-free-flow-em-rodovias-federais-concedidas-a-iniciativa-privada/
**[F33]** FHWA. Weigh-in-Motion Pocket Guide, Part 3: Calibration and Maintenance. https://www.fhwa.dot.gov/policyinformation/knowledgecenter/wim_guide/wim_guidebook_part3_070918_(508_compliant).pdf
**[F37]** Use of axle load spectra for estimating calibration drift in WIM systems. https://www.researchgate.net/publication/374498166_Use_of_axle_load_spectra_ALS_for_estimating_calibration_drift_in_weigh-in-motion_WIM_systems

### B · Dados públicos de disponibilidade de equipamentos

**[F38]** ARTESP. Índice de Disponibilidade de Equipamento. https://dadosabertos.artesp.sp.gov.br/pt_BR/dataset/?tags=pmv&tags=disponibilidade&tags=cftv
**[F39]** ARTESP. Recurso Disponibilidade, mai-ago 2023. https://dadosabertos.artesp.sp.gov.br/dataset/indice-de-disponibilidade-de-equipamento/resource/b2c9058b-640e-45f7-ba6b-97aa5fb2d939
**[F40]** ARTESP. Cadastro de Ativos. https://dadosabertos.artesp.sp.gov.br/pt_BR/group/rodovias?tags=equipamentos

### C · Método de detecção de deriva no WIM

**[M1]** University of Toronto. Evaluation of WIM Data Consistency based on Temporal Axle Load Spectra. https://utoronto.scholaris.ca/server/api/core/bitstreams/efac2ec7-4484-4117-9ac4-3a7f3058f607/content
**[M4]** UDOT. Utah Commercial Motor Vehicle Weigh-in-Motion, UT-06.10. https://udot.utah.gov/main_old/uconowner.gf?n=7876911406236960
**[M5]** TTI. Draft Guidelines for Portable WIM System Installation and Traffic Data Analysis. https://static.tti.tamu.edu/tti.tamu.edu/documents/5-6940-01-P1.pdf
**[M6]** University of Minnesota CTS. Traffic Data Quality Verification and Sensor Calibration for WIM. https://cts-d10resmod-prd.oit.umn.edu/pdf/cts-12-26.pdf
**[M7]** Relating Axle Load Spectra to Truck Gross Vehicle Weights and Volumes. https://www.researchgate.net/publication/245306901_Relating_Axle_Load_Spectra_to_Truck_Gross_Vehicle_Weights_and_Volumes
**[M9]** FHWA. Weigh-in-Motion Pocket Guide, Part 3, Apêndice F: checklists. https://www.fhwa.dot.gov/policyinformation/knowledgecenter/wim_guide/appendix_f_checklists.pdf
**[M10]** FHWA InfoPave. WIM System Field Calibration and Validation Summary Report, Ohio SPS-1. https://infopave.fhwa.dot.gov/InfoPave_Repository/Reports/C50/C50_20/C50_20_190/OH%20SPS-1%20(2011%20Validation).pdf
**[M11]** FHWA InfoPave. WIM System Field Calibration and Validation Summary Report, Delaware SPS-1. https://infopave.fhwa.dot.gov/InfoPave_Repository/Reports/A20%20-%20Program%20Documentation/A20_30%20-%20Special%20Data%20Collection%20Efforts/A20_30_20%20-%20Traffic%20Pooled-Fund%20Study/A20_30_20_60%20-%20Delaware%20(100100)/DE%20SPS-1%20(2010%20Validation).pdf

### D · Clima, acidentes e letalidade

**[E1]** Morgan & Morgan, citando FHWA. https://www.forthepeople.com/blog/weather-related-car-accident-statistics/
**[E2]** Pisano, P. A. U.S. Highway Crashes in Adverse Road Weather Conditions. AMS. https://ams.confex.com/ams/pdfpapers/133554.pdf
**[E5]** Análise dos dados abertos da PRF, jan a jul 2026 (trabalho de estudante). https://github.com/arthur-appel/analise_acidentes_PRF
**[E6]** Pipeline SQL sobre dados da PRF, 2025 (trabalho de estudante). https://github.com/9Arthur/acidentes-rodovias-sql
**[E7]** Rei do Trânsito, citando estudo da PRF sobre colisões traseiras em neblina. https://reidotransito.com.br/2026/06/24/o-que-fazer-quando-a-neblina-cobre-a-rodovia-prf-indica-cuidados-que-evitam-colisoes-no-inverno/
**[E33]** PRF. Seção de dados abertos de acidentes. https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos/dados-abertos-acidentes
**[E34]** PRF. Anuário 2025, fontes e notas. https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos/diest-arquivos/anuario-2025_final.html/@@display-file/file
**[E35]** PRF. Anuário 2020, com recorte por condição meteorológica. https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos/diest-arquivos/anuario-2020.html/@@display-file/file
**[E36]** ANTT. Demonstrativos de Acidentes por concessionária. https://dados.antt.gov.br/en/dataset/acidentes-rodovias/resource/d280c523-eaef-4d4d-9c08-1b8b6267ddcf

### E · Peso, fiscalização e metrologia legal

**[E14]** MPF, PGR-00437967/2024, recomendação sobre pesagem em rodovias federais. https://www.mpf.mp.br/o-mpf/unidades/procuradoria-geral-da-republica-pgr/noticias/mpf-recomenda-a-implementacao-de-sistema-de-pesagem-de-veiculos-em-rodovias-federais/ntsistemadepesagemrodoviasfederais-pdf-83c66957
**[E16]** RC Ambiental. Portaria INMETRO nº 19/2022. https://www.rcambiental.com.br/ver-ato/PORT-INMETRO-19-2022/01937d9f-e686-7311-9e89-678b1baa7487
**[E17]** ENACOR 2025. Estudo de caso de pavimentos para homologação de sistema de pesagem. https://enacorrapv.com.br/anais/2025/EC315.pdf
**[E18]** INMETRO. Portaria que moderniza a regulamentação para balanças rodoviárias dinâmicas. https://www.gov.br/inmetro/pt-br/centrais-de-conteudo/noticias/portaria-inmetro-moderniza-a-regulamentacao-para-balancas-rodoviarias-dinamicas-permitido-na-pesagem-de-veiculos-em-movimento
**[E40]** Inmetro, base de legislação. http://rweb01s.inmetro.gov.br/legislacao/
**[E41]** IPEM-AM, reproduzindo o Inmetro: Portaria nº 402/2024. https://ipem.am.gov.br/inmetro-publica-aprovacao-de-modelo-de-novo-sistema-de-pesagem-automatico-para-rodovias-brasileiras/
**[E43]** São Carlos no Toque. Eixo SP inova pesagem em movimento. https://saocarlosnotoque.com/eixo-sp-inova-pesagem-em-movimento-e-reduz-tempo-de-viagem-dos-caminhoneiros/

### F · Criticidade, FMEA e gestão de ativos

**[E21]** Fracttal. RPN na manutenção. https://www.fracttal.com/pt-br/blog/rpn-risk-priority-number
**[E22]** Tractian. Priorização por risco. https://tractian.com/blog/manutencao-mecanica-industrial-priorizacao-por-risco
**[E24]** Glocert. ISO 55001 Asset Criticality & Risk Management. https://www.glocertinternational.com/resources/guides/iso-55001-asset-criticality-and-risk-management/
**[E25]** CONBREPRO 2013. Métodos de análise de criticidade. http://anteriores.aprepro.org.br/conbrepro/2013/anais/artigos/gestaoproducao/20.pdf
**[A2]** A3A Engenharia. ISO 55000 e Gestão de Ativos. https://a3aengenharia.com.br/conteudo/artigos-tecnicos/iso-55000-gestao-de-ativos-iso-55001/
**[A3]** A3A Engenharia. Cadastro e Hierarquia de Ativos. https://a3aengenharia.com.br/conteudo/artigos-tecnicos/cadastro-hierarquia-ativos-tags-dados-manutencao/

### G · Curva P-F, RCM e manutenção preditiva

**[E29]** Manutenção Centrada em Confiabilidade: parâmetros e intervalos de execução. https://pt.linkedin.com/pulse/manuten%C3%A7%C3%A3o-centrada-em-confiabilidade-par%C3%A2metros-de-execu%C3%A7%C3%A3o-armada
**[E30]** O Setor Elétrico, fascículo de manutenção, capítulo XI. http://www.osetoreletrico.com.br/wp-content/uploads/2011/01/ed58_fasc_manutencao_capXI.pdf
**[E31]** Explainable Predictive Maintenance (arXiv), definição de vida útil remanescente. https://arxiv.org/pdf/2306.05120
**[W10]** IoT Data. Manutenção preditiva, preventiva e corretiva: a diferença na prática. https://iotdata.com.br/artigos/manutencao-preditiva-preventiva-e-corretiva-a-diferenca

### H · Rede, conectividade e estações meteorológicas em rodovia

**[W2]** Biblioteca Jurídica do Estado de SP. Wi-Fi nas rodovias de SP. https://www.bibliotecajuridica.sp.gov.br/wi-fi-nas-rodovias-de-sp-malha-viaria-concedida-ja-conta-com-mais-de-3-mil-pontos/
**[W3]** Diário do Litoral. Estado de São Paulo tem 350 quilômetros de rodovias com wi-fi. https://www.diariodolitoral.com.br/brasil/estado-de-sao-paulo-tem-350-quilometros-de-rodovias-com-wi-fi/128008/
**[W13]** Diário do Transporte. Estações meteorológicas nas rodovias paulistas. https://diariodotransporte.com.br/2024/10/18/estacoes-meteorologicas-nas-rodovias-paulistas-monitoram-condicoes-climaticas-em-tempo-real/
**[W14]** Via Araucária. Tecnologia ajuda a antecipar riscos com estações meteorológicas. https://viaaraucaria.com.br/releases/tecnologia-ajuda-a-antecipar-riscos-e-reforca-a-seguranca-viaria-com-estacoes-meteorologicas/
**[W15]** Pumatronix. Monitoramento climático para rodovias. https://pumatronix.com/blog-plugstation-monitoramento-climatico-rodovias/
**[W18]** Autocog. Classes DNIT de veículos pesados por eixos. https://autocog.com.br/classes-dnit

---


