# Registro de Progresso — Projeto Integrador

**Equipe:** Equipe McQueens 
**Turma:** Meca 3 Matutino 
**Professor técnico:** Arlindo Ricarte

Este arquivo deve registrar, de forma objetiva, o andamento semanal do projeto. A equipe não deve apagar registros anteriores. Caso o planejamento mude, a alteração deve ser descrita e justificada.

---

# Semana 1 — 16/09/2026 a 22/09/2026

## Planejado

- Conhecer o projeto e reunir todas as pesquisas necessárias.
- Definir as nossas metas e alinhá-las.
- Preencher o cronograma.
- Criar a estrutura inicial do repositório no GitHub.
- Solicitar o restante dos componentes na Colab.

## Concluído

- Pesquisas bibliográficas realizadas.
- Metas definidas e alinhadas.
- Cronograma preenchido e compartilhado via Class.
- Repositório organizado com `README.md`, `PLANEJAMENTO.md` e `PROGRESSO.md`.
- Componentes solicitados.

## Não concluído

- Arquitetura geral.

## Problemas ou impedimentos

- Dificuldade na criação dos arquivos do GitHub e organização das pastas. 

## Decisões técnicas da semana

- Utilizar o Fusion como programa para a modelagem da parte externa do carrinho.
- Foi decidido manter o ESP32 como controlador principal.
- Solicitação de uma protoboard menor para melhor encaixe no chassi, balanceando também o peso 

## Testes realizados

| Teste | Resultado |
|---|---|
| Alimentação do ESP32 em bancada | Funcionamento normal |
| Teste individual dos motores | Ambos funcionaram |

## Próximas ações

- Iniciar montagem mecânica.
- 

---

# Semana 2 — 23/09/2026 a 29/09/2026

## Planejado

- Montagem física do carrinho.
- Testes dos componentes eletrônicos.
- 

## Concluído

- Montagem física do carrinho.
- Testes dos componentes eletrônicos.
- Escolha definitiva das rodas e motores.

## Não concluído

- ____________________

## Problemas ou impedimentos

- Soldas dos cabos dos motores precisarão ser feitas.
- Roda boba com dificuldades de encaixe no chassi.
- Parte dos componentes com defeito no funcionamento.

## Decisões técnicas da semana

- Troca de componentes (ponte H, cabos jumper...) para verificar onde era a falha.

## Testes realizados

| Teste | Resultado |
|---|---|
| ____________________ | ____________________ |

## Próximas ações

- Testar e planejar uma carroceria leve para o carrinho.
- ____________________

---

# Semana 3 — 30/09/2026 a 06/10/2026

## Planejado
- Programação feita com os comandos essenciais para o funcionamento básico do carrinho.
- Conectar o Wi-fi do ESP32.
- Criar/achar uma interface provisória para o controle do carro.

## Concluído

- Conectar o Wi-fi do ESP32 com sucesso.
- Interface achada e testada(criada com IA).

## Não concluído

- ____________________

## Problemas ou impedimentos

- Dificuldades em achar uma interface boa.
- Um dos motores não funciona bem.

## Decisões técnicas da semana

- Interface usada para testes futuros.

## Testes realizados

| Teste | Resultado |
|---|---|
| ____________________ | ____________________ |


## Próximas ações

- Integrar uma bateria ao circuito.

---

# Semana 4 — 07/10/2026 a 13/10/2026

## Planejado

- Fazer ajustes finos no carrinho antes da avaliação.
- Organizar a posição dos componentes.
- Preparar toda a documentação técnica.
- Fazer com que o carrinho funcione corretamente.
  

## Concluído

- Ajustes finos realizados.
- Componentes organizados e fixados no chassi. 

## Não concluído

- Carrinho não funciona corretamente.
- Finalização da documentação técnica.
  

## Problemas ou impedimentos

- A roda direita do nosso carrinho estava girando somente para trás, assim, impedindo que o carrinho andasse para frente em sua tragetória normal.
- Alguns cabos que antes já estavam soldados começaram a se soltar e a prejudicar a comunicação com os componentes.

## Decisões técnicas da semana

- Soldar novamente os jumpers.
- Prender a bateria e alguns outros componentes que estavam posicionados no chassi com fita isolante.
- Uso de isopor na parte de baixo da Ponte H, tanto para melhor fixação, quanto para que o chassi não ficasse aranhado ao decorrer dos testes.

## Testes realizados

| Teste | Resultado |
|---|---|
| Interação da página de controle para movimento das rodas | Roda direita não funciona em um dois sentidos  |
| Condutividade dos fios | Todos conduzindo perfeitamente |


## Próximas ações

- Seguir atualizando a documentação técnica.
- Novos testes dos motores sem a Ponte H.

---

# Semana 5 — 14/10/2026 a 20/10/2026

## Planejado

- Preparar a demonstração mínima para a 1ª Avaliação com o orientador.
- Revisar a documentação do repositório.
- Resolver o problema da roda da semana anterior.
- Comparar o cronograma planejado com o desenvolvimento realizado.

## Concluído

- Demonstração mínima preparada.
- Revisão da documentação do repositório.
- Problema da roda resolvido.

## Não concluído

- Comparação do cronograma planejado com o desevolvido até o momento.

## Problemas ou impedimentos

- Avaliação com o orientador adiantada para o dia 20/10, o que nos fez reorganizar a agenda.
  

## Decisões técnicas da semana

- Trocar as portas onde estavam conectadas as entradas "IN3" e "IN4" da ponte H até o ESP32, resolvendo o problema se sentido da roda direita que antes só girava para trás.

## Demonstração preparada para a AP1

Descrever qual subsistema ou conjunto de subsistemas será demonstrado na bancada.

## Situação geral na AP1

### Entregas concluídas

- Carrinho funcionando
- Programação rodando normalmente

### Entregas parcialmente concluídas

- Parte física 

### Entregas não concluídas

- Esquema elétrico

### Principais alterações em relação ao planejamento original

- Alteração no código
- Remoção das plaquinhas de MDF que serviam de apoio para os motores\rodas

### Justificativas

- Algumas estavam danificadas devido aos esforços ao longo do processo

---

# Semana 6 — 21/10/2026 a 27/10/2026


## Planejado

- Reavaliar o carrinho
- Resolver problema de direção das Rodas (sincronização)

## Concluído

- Reavaliação baseada nas orientações do professor
- Sincronização das rodas

## Não concluído

- 

## Problemas ou impedimentos

- Fio do PWM com mal contato
- Apresentação das Biomaket's pela disciplina de Biologia

## Decisões técnicas da semana

- Refazer as soldas
- Troca de cabos com problema 

## Testes realizados

| Teste | Resultado |
|Sincronia das rodas| Rodas sincronizadas|
| Continuidade dos fios | Continuidade atestada |

## Próximas ações

- Aumentar a potência dos motores
- 

## Semana 7 — 28/10/2026 a 03/11/2026

## Planejado
- Designer externo
- Estratégias para melhor desempenho do carrinho
- Troca de bateria

## Concluído
- troca de bateria

## Não concluído
- Designer externo

## Problemas e impedimentos
- Bateria descarregou

## Decisão técnica da semana
-Trocar bateria

## Testes realizados

| Teste | Resultado |
| Teste da bateria | Valor individual de 3V|

## Próximas ações

- Revisar a documentação para a 2ª Avaliação
- Rodas sincronizadas


## Semana 8 — 04/11/2026 a 10/11/2026

## Planejado
- Preparar a demonstração mínima para a 1ª Avaliação com o orientador.
- Revisar a documentação do repositório.
- Comparar o cronograma planejado com o desenvolvimento realizado.


## Concluído
- Demonstração mínima preparada.
- Revisão da documentação do repositório.

## Não concluído 
-

## Problemas e impedimentos da semana
- Prova do Enem que que inviabilizou encontros produtivos

## Decisão técnica da semana 
- Trocar bateria
- Acréscimo do Regulador de tensão
- Aumento da tensão do circuito


## Testes realizados

| Teste  | Resultado |
| Teste de potência dos motores | Motor mais veloz|

## Próximas ações
- Modelar novo chassi para 4 rodas, que por consequência nos fará modificar todo o circuito
- Iniciar novos testes
- Configurar o código para o volante 

 
## Semana 9 — 11/11/2026 a 17/11/2026

## Planejado
- Realizar testes cronometrados
- Finalizar o código
- Adicionar o servo motor
- Ajustes para melhor desempenho do carrinho


## Concluído
- Servo motores adicionados
- Ajustes realizados e novas baterias implementadas

## Não concluído 
- Realizar testes cronometrados
- Finalizar o código

## Problemas e impedimentos da semana
- Uma das rodas inferiores não funciona
- 

## Decisão técnica da semana 
- 


## Testes realizados

| Teste  | Resultado |
| Teste de potência dos motores | Motor mais veloz|

## Próximas ações
- Modelar novo chassi para 4 rodas, que por consequência nos fará modificar todo o circuito
- Iniciar novos testes
- Configurar o código para o volante

## Próximas ações
- Modelar novo chassi para 4 rodas, que por consequência nos fará modificar todo o circuito
- Iniciar novos testes
- Configurar o código para o volante 

 
## Semana 10 — 18/11/2026 a 24/11/2026

## Planejado
- Melhorar o código para o funcionamento do carro
- Produção de novo chassi
- Organização dos componentes sobre a plaquinha (chassi)
- Realizar troca das baterias 

## Concluído
- Melhorar o código para o funcionamento do carro
- Produção de novo chassi
- Organização dos componentes sobre a plaquinha (chassi)
- Realizar troca das baterias 

## Não concluído 
- 

## Problemas e impedimentos da semana
- Carro dando tranco pois estava se conectando a rede Litec 

## Decisão técnica da semana 
- Trocar as conexões de alguns jumpers


## Testes realizados

| Teste  | Resultado |
| Trocar o ambiente onde o carrinho estava | Detectado que enquanto o carrinho estava próximo a rede Litec os 
"trancos" começam instantâneamente |

## Próximas ações
- Conectar ao volante


## Semana 11 — 25/11/2026 a 01/12/2026

## Planejado
- Melhorar o código para o funcionamento do carro
- Realizar teste no volante
- Finalizar esquema elétrico
- Comparar andamento com o cronograma

## Concluído
- Realizar teste no volante
- Finalizar esquema elétrico
- Comparar andamento com o cronograma

## Não concluído 
- Melhorar o código para o funcionamento do carro (ainda em melhoramento)

## Problemas e impedimentos da semana
- Carro ainda dando tranco

## Decisão técnica da semana 
- Modelagem da carcaça e rodas do carrinho 

## Testes realizados

| Teste  | Resultado |
|  |  |

## Próximas ações
- Continuar testes pelo volante
- Seguir modificando o código


## Semana 12 — 02/12/2026 a 08/12/2026

## Planejado
- Melhorar o código para o funcionamento do carro
- Realizar testes no volante

## Concluído
- Realizar testes no volante
- Código segue sendo melhorado

## Não concluído 
- 
## Problemas e impedimentos da semana
- volante oscilando entre valores que afeta diretamente no movimento das rodas dianteiras

## Decisão técnica da semana 
- Usar outra função que controle os valores do volante 
- Trocar chssi 
- Trocar bateria por pilhas 
- Receber nova carcaça e fazer todas mudanças possíveis no chassi

## Testes realizados

| Teste  | Resultado |
| Volante quanto a oscilação | carrinho não responde |

## Próximas ações
- Continuar testes pelo volante
- Seguir modificando o código


## Semana 13 — 09/12/2026 a 15/12/2026

## Planejado
- Melhorar o código para o funcionamento do carro
- Realizar testes no volante, como nas semanas anteriores
- utilizar cronômetro e otimizar o tempo
- Melhorar carrinho em seus aspetos eletrônicos

## Concluído
- Melhorar o código para o funcionamento do carro

## Não concluído 
-

## Problemas e impedimentos da semana
- Problema de tremedeira não solucionado (suspeitamos que seja o servo ou a programação)
- Plaquinhas de sustentação do servo instáveis

## Decisão técnica da semana 
- Dividir o grupo em dois a fim de encontrar soluções o mais rápido possível em relação a tremedeira e instabilidade 

## Testes realizados

| Teste  | Resultado |
|  | |

## Próximas ações
- Testes no volante cronometrados

## Semana 14 — 16/12/2026 a 18/12/2026

## Planejado
- Realizar testes no volante com cronômetro
- Utilizar câmera embarcada através do próprio celular
- Identificar problema na comunicação
- Definir estrutura final
 
## Concluído
- Realizar testes no volante com cronômetro
- Utilizar câmera embarcada através do próprio celular
- Identificar problema na comunicação
- Definir estrutura final


## Não concluído 
- 

## Problemas e impedimentos da semana
- Problemas na estrutura do código e funções possivelmente erradas
- Pilhas com corrente insuficiente
- Instabilidade na estrutura do servo motor
- Fixação da câmera no chassi

## Decisão técnica da semana 
- Usar língua de sapo para prender o celular
- Cortar placas de madeira para o suporte do servo
- Não desistir

## Testes realizados

| Teste  | Resultado |
| Teste individual das partes componentes do código  |  Código respondendo no carrinho |


## Próximas ações
- Corrida final
