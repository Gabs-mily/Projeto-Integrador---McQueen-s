#include <WiFi.h>
#include <ESP32Servo.h>
#include <PubSubClient.h>
#include <ArduinoJson.h>


const char* ssid = "LITEC";
const char* password = "liteclitec";

const char* mqtt_server = "192.168.168.101";
const int mqtt_port = 1883;

const char* mqtt_topic = "dados_volante";

const int ID_EQUIPE = 3;

WiFiClient espClient;
PubSubClient client(espClient);


const int ENA = 33;
const int IN1 = 25;
const int IN2 = 27;

const int IN3 = 32;
const int IN4 = 12;
const int ENB = 13;



Servo Smotor;

const int SERVO_PIN = 14;

const int ANGULO_CENTRO = 90;
const int ANGULO_MIN = 45;
const int ANGULO_MAX = 135;


const int PWM_MIN = 200;
const int PWM_MAX = 255;

int VELOCIDADE = 0;

float volante = 0.0;
float pedal = 0.0;

unsigned long ultimoComando = 0;

const unsigned long TEMPO_SEGURANCA = 700;


void parar() {

  digitalWrite(IN1, LOW);
  digitalWrite(IN2, LOW);

  digitalWrite(IN3, LOW);
  digitalWrite(IN4, LOW);

  ledcWrite(ENA, 0);
  ledcWrite(ENB, 0);

  VELOCIDADE = 0;
}

void frente() {

  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);

  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW);

  ledcWrite(ENA, VELOCIDADE);
  ledcWrite(ENB, VELOCIDADE);
}


void re() {

  digitalWrite(IN1, LOW);
  digitalWrite(IN2, HIGH);

  digitalWrite(IN3, LOW);
  digitalWrite(IN4, HIGH);

  ledcWrite(ENA, VELOCIDADE);
  ledcWrite(ENB, VELOCIDADE);
}

void controlarPedal(float valor) {

  valor = constrain(valor, -1.0, 1.0);

  
  if (abs(valor) < 0.02) {
    parar();
    return;
  }


  float intensidade = abs(valor);

  VELOCIDADE = map(
    (int)(intensidade * 100),
    0,
    100,
    PWM_MIN,
    PWM_MAX
  );


  if (valor > 0) {
    frente();
  }
  else {
    re();
  }
}


void controlarVolante(float valor) {

  valor = constrain(valor, -1.0, 1.0);

  int angulo = map(
    (int)(valor * 100),
    -100,
    100,
    ANGULO_MIN,
    ANGULO_MAX
  );

  Smotor.write(angulo);
}


void callback(
  char* topic,
  byte* payload,
  unsigned int length
) {


  StaticJsonDocument<128> doc;

  DeserializationError erro =
    deserializeJson(doc, payload, length);

  if (erro) {
    Serial.println("Erro ao ler JSON");
    return;
  }


  int id = doc["id"] | 0;

  if (id != ID_EQUIPE) {
    return;
  }


  float novoVolante = doc["volante"] | 0.0;
  float novoPedal = doc["pedal"] | 0.0;


  volante = constrain(novoVolante, -1.0, 1.0);
  pedal = constrain(novoPedal, -1.0, 1.0);

  // ATUALIZA O TEMPO DE COMUNICACAO

  ultimoComando = millis();

  // ENVIA OS VALORES PARA OS CONTROLES

  controlarVolante(volante);
  controlarPedal(pedal);

  // MONITOR SERIAL

  Serial.print("Volante: ");
  Serial.print(volante);

  Serial.print(" | Pedal: ");
  Serial.println(pedal);
}

// ======================================
// CONECTAR AO WIFI
// ======================================

void conectarWiFi() {

  WiFi.begin(ssid, password);

  Serial.print("Conectando ao WiFi");

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println();
  Serial.println("WiFi conectado!");

  Serial.print("IP do carrinho: ");
  Serial.println(WiFi.localIP());
}

// ======================================
// CONECTAR AO MQTT
// ======================================

void conectarMQTT() {

  while (!client.connected()) {

    Serial.print("Conectando ao MQTT...");

    String nome = "Carrinho_Equipe_3";

    if (client.connect(nome.c_str())) {

      Serial.println("Conectado!");

      client.subscribe(mqtt_topic);

      Serial.println("Inscrito no topico:");
      Serial.println(mqtt_topic);

    }
    else {

      Serial.print("Falha. Codigo: ");
      Serial.println(client.state());

      delay(2000);
    }
  }
}

// ======================================
// SETUP
// ======================================

void setup() {

  Serial.begin(115200);

  // PINOS DOS MOTORES

  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);

  pinMode(IN3, OUTPUT);
  pinMode(IN4, OUTPUT);

  // PWM DOS MOTORES

  ledcAttach(ENA, 1000, 8);
  ledcAttach(ENB, 1000, 8);

  // SERVO

  Smotor.setPeriodHertz(50);
  Smotor.attach(SERVO_PIN, 500, 2400);

  Smotor.write(ANGULO_CENTRO);

  // PARADA INICIAL

  parar();

  // WIFI

  conectarWiFi();

  // MQTT

  client.setServer(mqtt_server, mqtt_port);
  client.setCallback(callback);

  conectarMQTT();

  ultimoComando = millis();

  Serial.println("CARRINHO PRONTO!");
}

// ======================================
// LOOP
// ======================================

void loop() {

  // VERIFICA WIFI

  if (WiFi.status() != WL_CONNECTED) {

    parar();

    WiFi.reconnect();
    delay(500);

    return;
  }

  if (!client.connected()) {

    parar();
    conectarMQTT();
  }

  client.loop();

  // PROTECAO DE COMUNICACAO

  if (millis() - ultimoComando > TEMPO_SEGURANCA) {

    parar();

    volante = 0;
    pedal = 0;

    Smotor.write(ANGULO_CENTRO);
  }
}
