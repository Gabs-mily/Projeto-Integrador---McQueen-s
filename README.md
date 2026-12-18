# Projeto Integrador — Competição de Carrinhos

## Equipe

**Nome da equipe:** McQueens 
**Turma:** Meca 3 Matutino
**Professor técnico:** Arlindo Ricarte

### Integrantes e áreas de atuação

| Integrante | Área principal | Responsabilidades |
|---|---|---|
| Felipe Matheus | Piloto e calibração | Testes de dirigibilidade, calibração e operação |
| Ana Vitória | Mecânica | Chassi, direção, transmissão e montagem |
| Jamily Gabriele | Projeto e documentação | Arquitetura, desenhos, organização da documentação |
| Kaynara Lima | Eletrônica e integração elétrica | Alimentação, drivers, motores, sensores e conexões|
| Maria Clara | Software e controle | Comunicação, controle, sensores e automação |

> As áreas acima indicam a responsabilidade principal de cada integrante, mas o trabalho pode ser compartilhado entre a equipe.

---

## 1. Objetivo do projeto

Desenvolver um veículo terrestre em pequena escala para participação na Competição de Carrinhos do Projeto Integrador. O veículo deverá percorrer a pista definida pela organização, respeitando os requisitos do regulamento e utilizando a interface de controle disponibilizada.

---

## 2. Conceito da solução

- Arquitetura de tração: diferencial com dois motores;
- Direção: Servo Motor;
- Controlador principal: Volante físico;
- Driver de motores: ponte H;
- Câmera embarcada: Celular com IP Webcam;
- Estratégia de alimentação: Baterias de Íon-lítio Cilíndrica - 3 x 3,7V;

---

## 3. Arquitetura geral


```text
[ Volante / Controle (Interface programada) ]
        |
        | UDP (Via Wi-Fi / Baixa latência)
        v
      ESP32
        |
        -----------------------+--> controle dos motores
        |
        +--> Servo Motor
        |
        +--> MQTT --> telemetria

Celular embarcado --> transmissão de vídeo
```

### Subsistemas

- **Mecânica:** composta por um chassi de acrílico, duas rodas motrizes e dois motores elétricos, responsáveis pela estrutura física e pela movimentação do protótipo.
- **Eletrônica:** constituída por um ESP32, uma ponte H, um regulador de tensão, uma protoboard e conexões por jumpers. Esse conjunto realiza o processamento dos sinais e o acionamento dos motores, permitindo controlar a direção e a velocidade do carrinho.
- **Software:** desenvolvido na Arduino IDE, responsável pela programação do ESP32 e pela execução dos comandos de controle e movimentação do protótipo.
- **Comunicação:** responsável pela transmissão dos comandos entre a interface de controle (volante) e o ESP32, permitindo o controle remoto do carrinho (Protocolo MQTT)
- **Alimentação:** composta por um conjunto de baterias responsáveis pelo fornecimento de energia elétrica ao sistema, com auxílio do regulador de tensão para adequar a alimentação dos componentes.

---

## 4. Estado atual do desenvolvimento

Atualizar esta seção ao longo do projeto.

### Concluído

- [X] Definição da arquitetura geral
- [X] Projeto mecânico inicial
- [X] Diagrama elétrico inicial
- [X] Comunicação com o sistema da organização
- [x] Controle dos motores em bancada
- [X] Integração mecânica
- [X] Integração eletroeletrônica
- [X] Teste do veículo em movimento
- [X] Integração da câmera
- [ ] Outros: ____________________

### Em desenvolvimento

- Carroceria e chassi novos (já os oficiais).

### Pendências principais

- Testes com o Volante. Para isso, estamos realizando modificações no código.
- Testes cronometrados.


## 5. Planejamento

O planejamento semanal da equipe está disponível em:

[`PLANEJAMENTO.md`](PLANEJAMENTO.md)
[Progresso Mecânico - PI.pdf](https://github.com/user-attachments/files/36548754/Progresso.Mecanico.-.PI.pdf)


O registro semanal de atividades está disponível em:

[`PROGRESSO.md`](PROGRESSO.md)
[PROGRESSO.md](https://github.com/user-attachments/files/36548707/PROGRESSO.md)

---

## 6. Documentação técnica

Organizar a documentação técnica, preferencialmente, nas seguintes pastas:

```text
docs/
├── Mecanica/
├── Eletrônica/
├── Software/
└── Projetista/
```

### Documentos disponíveis

- Arquitetura geral: [ARQUITETURA GERAL - PROJETO INTEGRADOR.pdf](https://github.com/user-attachments/files/36550102/ARQUITETURA.GERAL.-.PROJETO.INTEGRADOR.pdf)
- Diagrama elétrico: [Uploading PROJETO ELETRICO MCQUEEN.epro2…]()
- Documentação do software:[Uploading CODIGO.INO.ino…]()
- Lista de materiais: [LISTA DE MATERIAS PROJETO INTEGRADOR.pdf](https://github.com/user-attachments/files/36549006/LISTA.DE.MATERIAS.PROJETO.INTEGRADOR.pdf)
- Registros do que foi testado: [Progresso Mecânico - PI.pdf](https://github.com/user-attachments/files/36549014/Progresso.Mecanico.-.PI.pdf)


---

## 7. Materiais e componentes

| Item | Quantidade | Origem | Situação |
|---|---:|---|---|
| ESP32 | 1 | Kit da organização | Disponível |
| Motor DC | 2 | Kit da organização | Disponível |
| Driver de motor  | 1 | Kit da organização | Disponível |
| Chassi | 1 | Equipe | disponível |
| Rodas | 4 | Kit da organização | Disponível |
| Servo Motor | 1 | Organização | Disponível |
| Baterias | 3 | Organização | Disponível |
| Regulador de tensão | 1 | Organização | Disponível |

---

## 8. Comunicação com a organização

### Comandos

- Protocolo: UDP unicast
- Porta: 5000
- Formato: JSON em UTF-8
- Frequência nominal: 60 Hz
  
- sequencia: 123,
- volante: 0,
- aceleracao: 0,
- habilitado: true


### Telemetria

- Protocolo: MQTT 3.1.1 sobre TCP
- Porta: 1883
- Tópico previsto: dados_volante

Os campos definitivos de telemetria serão definidos pela equipe em conjunto com os professores.

---

## 9. Testes realizados

Registrar os testes relevantes do projeto. Para registros mais detalhados, utilizar `docs/testes/`.

| Data | Teste | Resultado | Próxima ação |

| 16/09/2026 | Alimentação do ESP em bancada | funcionamento normal | Iniciar montagem mecânica |

| 07/10/2026 | Interação da página de controle pra movimentação das rodas | roda direita não funciona em um dos dois sentidos | novos testes dos motores sem ponte H |

| 21/10/2026 | Sincronia das rodas | rodas sincronizadas | Aumentar a potência dos motores |

| 11/11/2026 | Teste de potência dos motores | motores mais velozes | configurar o código para o voltante |

---

## 10. Observações
Já nos últimos preparativos, ficamos bastante em dúvida e apreensivos se o carrinho de fato daria certo e estaria preparado para a competição. Nesse caso, começamos a desenvolver um outro carrinho com componentes restantes do material que também foram pegos na Colab, porém, com muito esforço, conseguimos finalizar o carrinho e encontrar o problema. Sabendo exatamente o que fazer e em quais pontos fornecer melhorias (que por sinal era no código), conseguimos finalmente fazer a conexão no volante e iniciar os primeiros testes cronometrados. 
