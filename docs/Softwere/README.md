#include <WiFi.h>
#include <ESP32Servo.h>
#include <PubSubClient.h>
#include <ArduinoJson.h>


const char* ssid = "projetoIntegrador";
const char* password = "integrador";

const char* mqtt_server = "192.168.0.101";
const int mqtt_port = 1883;

const char* mqtt_topic = "dados_volante";

const int ID_EQUIPE = 9;

WiFiClient espClient;
PubSubClient client(espClient);

const int IN3 = 13;
const int IN4 = 12;
const int ENB = 32;

Servo Smotor;

const int SERVO_PIN = 25;

const int ANGULO_CENTRO = 85;
const int ANGULO_MIN = 70;
const int ANGULO_MAX = 100;

const int passos_volante = 3;
const float intervalo_volante = 1.0 / passos_volante;
const float graus = 5.0;

const int PWM_MIN = 150;
const int PWM_MAX = 255;

int VELOCIDADE = 0;

float volante = 0.0;
float pedal = 0.0;

unsigned long ultimoComando = 0;

const unsigned long TEMPO_SEGURANCA = 700;


void parar() {
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, LOW);


  ledcWrite(ENB, 0);
  VELOCIDADE = 0;
}

void frente() {
  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW);

  ledcWrite(ENB, VELOCIDADE);
}

void re() {
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, HIGH);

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
    PWM_MAX);
 Serial.println(VELOCIDADE);
  if (valor > 0) {
      Serial.println("COMANDO: FRENTE");
    frente();
  } else {
      Serial.println("COMANDO: RE");
    re();
  }
}

void controlarVolante(float valor) {

  int angul;

  if (valor <= -0.85) {
    angul = 70;
      Smotor.write(70);
  }
  else if (valor <= -0.50) {
    angul = 75;
      Smotor.write(75);
  }
  else if (valor <= -0.15) {
    angul = 80;
      Smotor.write(80);
  }
  else if (valor < 0.15) {
    angul = 85;
      Smotor.write(85);
  }
  else if (valor < 0.50) {
    angul = 90;
      Smotor.write(90);
  }
  else if (valor < 0.85) {
    angul = 95;
      Smotor.write(95);
  }
  else {
    angul = 100;
      Smotor.write(100);
  }

  Serial.print("Volante: ");
  Serial.print(valor);
  Serial.print(" | Angulo: ");
  Serial.println(angul);


 /* valor = constrain(valor, -1.0, 1.0);


  int passo = round(valor* passos_volante);
  int angulo = ANGULO_CENTRO + ( passo*graus);

  angulo = constrain( angulo, ANGULO_MIN, ANGULO_MAX);

  Smotor.write(angulo);


  Serial.print("Volante: ");
  Serial.print(valor);

  Serial.print(" | Angulo: ");
  Serial.println(angulo); */
}

void callback(char* topic, byte* payload, unsigned int length) {
  StaticJsonDocument<128> doc;

  DeserializationError erro =
    deserializeJson(doc, payload, length);

  if (erro) {
    Serial.println("Erro ao ler JSON");
    return;
  }

  int id = doc["car_id"] | 0;
  // id verificar

  Serial.println(id);
  if (id != ID_EQUIPE) {


    Serial.println("Mensagem de outra equipe ignorada");

    return;
  }

  float novoVolante = doc["volante"] | 0.0;
  float novoPedal = doc["acelerador"] | 0.0;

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

void conectarMQTT() {

  while (!client.connected()) {

    Serial.print("Conectando ao MQTT...");

    String nome = "Carrinho_Equipe_3";

    if (client.connect(nome.c_str())) {

      Serial.println("Conectado!");

      client.subscribe(mqtt_topic);

      Serial.println("Inscrito no topico:");
      Serial.println(mqtt_topic);

    } else {

      Serial.print("Falha. Codigo: ");
      Serial.println(client.state());

      delay(2000);
    }
  }
}

void setup() {

  Serial.begin(115200);

  pinMode(IN3, OUTPUT);
  pinMode(IN4, OUTPUT);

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


}
