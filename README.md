
crie o projeto de oculos inteligente esp32

Pensou por 1m 6s
Projeto: Óculos Inteligentes com ESP32 – Orientação e Detecção de Obstáculos por Áudio
Projeto em desenvolvimento Protótipo 1.0

Empowering the Visually Impaired: The Story Behind EchoVision | by ShrikarBende | Feb, 2026 | Medium

Arduino Obstacle-Detecting Glasses with Ultrasonic Sensor | Science Project

A Multi-Platform Electronic Travel Aid Integrating Proxemic Sensing for the Visually Impaired | MDPI

1. Apresentação do projeto
O projeto consiste no desenvolvimento de óculos inteligentes utilizando um ESP32 DevKit e um sensor laser VL53L0X, capazes de identificar obstáculos à frente do usuário e transmitir alertas sonoros por meio de um smartphone Android.

O objetivo é desenvolver uma tecnologia assistiva de baixo custo que ajude pessoas com deficiência visual ou baixa visão a perceber obstáculos durante seus deslocamentos.

O sistema funcionará da seguinte maneira:

O sensor laser mede continuamente a distância até os objetos.

O ESP32 interpreta as medições.

O ESP32 transmite os dados por Bluetooth Low Energy (BLE).

O aplicativo Android recebe as informações.

O celular transforma os alertas em mensagens de voz.

O usuário escuta as orientações por fones Bluetooth.

Nome do projeto: Óculos Inteligentes com Sensor Laser de Distância e Orientação por Áudio.

2. Objetivos
Detectar obstáculos à frente do usuário.

Medir distâncias em tempo real.

Emitir alertas de voz automaticamente.

Utilizar comunicação sem fio entre óculos e celular.

Desenvolver um equipamento portátil, econômico e de fácil utilização.

Criar uma plataforma que permita futuras expansões com GPS, bússola e navegação inteligente.

3. Arquitetura do sistema
Adafruit VL53L0X Time of Flight Distance Sensor - ~30 to 1000mm - The Pi Hut

Sensor VL53L0X

Detecta obstáculos e mede distâncias.
Jual ESP32 ESP-32 DEVKIT V1 Board 30 Pin Wifi Bluetooth BLE Microcontroller | Shopee Indonesia

ESP32 DevKit

Processa as medições e envia os dados via BLE.
Bluetooth Low Energy
adbコマンドでAndroid端末とパソコン間でファイルをコピーする | virtualiment

Aplicativo Android

Recebe os dados e converte alertas em fala.
Coby Mini True Wireless Earbuds | Compact Lightweight in-Ear Headphones w/Case | World's Smallest Wireless Ear Buds w/Built-in Mic | Wireless Headphones, Bluetooth Headphones w/ 12-HR Play (Black) - Walmart.com

Fones Bluetooth

Reproduzem as orientações sonoras.
4. Componentes necessários
Lista de materiais para o primeiro protótipo.

Componente

Quantidade

Função

ESP32 DevKit V1

1

Unidade central

Sensor VL53L0X

1

Medição de distância

Óculos com armação resistente

1

Estrutura

Bateria Li-ion 3,7 V

1

Alimentação

Módulo carregador TP4056 protegido

1

Recarga da bateria

Conversor elevador 5 V

1

Alimentação regulada, se necessário

Fones Bluetooth

1

Alertas de voz

Smartphone Android

1

Aplicativo de voz

Fios e mini protoboard

1 conjunto

Montagem

Jual ESP32 ESP-32 DEVKIT V1 Board 30 Pin Wifi Bluetooth BLE Microcontroller | Shopee Indonesia

VL53L0X Time-of-Flight Distance Sensor Breakout GY-VL53L0XV2 Module for Arduino | eBay

Wearable health devices, smart glasses, cloth pcb, esp32 sensor based tracker by Chard_wealth | Fiverr

5. Ligações eletrônicas
O primeiro protótipo utilizará somente um sensor VL53L0X conectado ao ESP32 pela interface I²C.

【ESP32】I2Cの使い方（C言語）Legacy版

Tabela de conexões
VL53L0X

ESP32 DevKit

VIN

3V3

GND

GND

SDA

GPIO 21

SCL

GPIO 22

XSHUT

Não conectado

GPIO1

Não conectado

Atenção: alimente o sensor com 3,3 V para esta montagem. Não conecte a bateria diretamente aos pinos do ESP32 ou do sensor.

Alimentação
Para o primeiro teste, recomendo alimentar o ESP32 pela USB. Depois, podemos instalar uma bateria recarregável com circuito de proteção e regulador adequado, dimensionados conforme a corrente exigida pelo conjunto.

6. Posicionamento dos componentes nos óculos
A Multi-Platform Electronic Travel Aid Integrating Proxemic Sensing for the Visually Impaired | MDPI

Radar Glasses : 14 Steps (with Pictures) - Instructables

Fundación Comuntia

Posicionamento sugerido:

Sensor VL53L0X: na parte frontal da armação, apontado para a direção do deslocamento.

ESP32: em uma pequena caixa na lateral da haste ou em um módulo externo durante os testes.

Bateria: na haste oposta ou em suporte externo.

Smartphone: guardado no bolso.

Fones: conectados ao celular por Bluetooth.

O sensor deve ficar firme, sem obstruções na frente da janela óptica.

7. Funcionamento dos alertas
O sistema terá três níveis de alerta:

Distância detectada

Mensagem de voz

Acima de 200 cm

Caminho livre

101 a 200 cm

Atenção, obstáculo à frente

51 a 100 cm

Cuidado, obstáculo próximo

Até 50 cm

Pare! Obstáculo muito próximo

Esses limites são parâmetros iniciais de desenvolvimento e deverão ser calibrados em testes reais.

8. Código completo do ESP32
O código abaixo realiza:

Inicialização do sensor VL53L0X.

Leitura contínua da distância.

Classificação do nível de perigo.

Comunicação Bluetooth BLE.

Envio das informações ao Android.

Notificações de distância em tempo real.

Bibliotecas necessárias
No Arduino IDE, instale:

Adafruit VL53L0X.

Adafruit BusIO (dependência da biblioteca).

Utilize a biblioteca BLE disponível no pacote ESP32 da Espressif.

Código Arduino

#include <Wire.h>
#include <Adafruit_VL53L0X.h>
#include <BLEDevice.h>
#include <BLEServer.h>
#include <BLEUtils.h>
#include <BLE2902.h>

// SENSOR
Adafruit_VL53L0X sensor = Adafruit_VL53L0X();

// UUID BLE - UART
#define SERVICE_UUID \
"6E400001-B5A3-F393-E0A9-E50E24DCCA9E"

#define TX_UUID \
"6E400003-B5A3-F393-E0A9-E50E24DCCA9E"

BLECharacteristic *txCharacteristic;

bool conectado = false;

int ultimaFaixa = -1;
unsigned long ultimaLeitura = 0;

class ServidorCallbacks : public BLEServerCallbacks {
  void onConnect(BLEServer* server) override {
    conectado = true;
  }

  void onDisconnect(BLEServer* server) override {
    conectado = false;
    BLEDevice::startAdvertising();
  }
};

void enviarBLE(String mensagem) {
  if (!conectado) return;

  txCharacteristic->setValue(mensagem.c_str());
  txCharacteristic->notify();
}

void iniciarBluetooth() {
  BLEDevice::init("OCULOS_INTELIGENTES");

  BLEServer *server = BLEDevice::createServer();

  server->setCallbacks(new ServidorCallbacks());

  BLEService *service =
    server->createService(SERVICE_UUID);

  txCharacteristic =
    service->createCharacteristic(
      TX_UUID,
      BLECharacteristic::PROPERTY_NOTIFY
    );

  txCharacteristic->addDescriptor(
    new BLE2902()
  );

  service->start();

  BLEAdvertising *advertising =
    BLEDevice::getAdvertising();

  advertising->addServiceUUID(SERVICE_UUID);
  advertising->start();
}

void setup() {
  Serial.begin(115200);

  Wire.begin(21, 22);

  Serial.println("Iniciando oculos inteligentes...");

  if (!sensor.begin()) {
    Serial.println("ERRO: VL53L0X nao encontrado!");
    while (true) {
      delay(1000);
    }
  }

  iniciarBluetooth();

  Serial.println("Sistema iniciado!");
  Serial.println("Aguardando conexao Android...");
}

void loop() {

  if (millis() - ultimaLeitura < 150) {
    return;
  }

  ultimaLeitura = millis();

  VL53L0X_RangingMeasurementData_t medida;

  sensor.rangingTest(&medida, false);

  if (medida.RangeStatus != 4) {

    int distancia = medida.RangeMilliMeter;

    int faixa;
    String mensagem;

    if (distancia <= 500) {
      faixa = 3;
      mensagem = "PARE: obstaculo muito proximo";
    }
    else if (distancia <= 1000) {
      faixa = 2;
      mensagem = "Cuidado: obstaculo proximo";
    }
    else if (distancia <= 2000) {
      faixa = 1;
      mensagem = "Atencao: obstaculo a frente";
    }
    else {
      faixa = 0;
      mensagem = "Caminho livre";
    }

    Serial.print("Distancia: ");
    Serial.print(distancia);
    Serial.print(" mm | ");

    Serial.println(mensagem);

    // Envia quando muda a faixa
    // ou periodicamente na mesma faixa
    static unsigned long ultimoEnvio = 0;

    if (faixa != ultimaFaixa ||
        millis() - ultimoEnvio >= 2000) {

      String dados =
        String(distancia) + ";" +
        String(faixa) + ";" +
        mensagem;

      enviarBLE(dados);

      ultimaFaixa = faixa;
      ultimoEnvio = millis();
    }

  } else {

    Serial.println("Leitura fora do alcance");
  }
}

Exemplo de dados enviados pelo ESP32:

850;2;Cuidado: obstaculo proximo
420;3;PARE: obstaculo muito proximo
2500;0;Caminho livre
Observação: o código utiliza notificações BLE e não reproduz áudio diretamente. A conversão em voz será feita pelo aplicativo Android.

9. Desenvolvimento do aplicativo Android
O aplicativo será responsável por receber os dados do ESP32 e transformar as mensagens em voz.

Receiving data from Arduino using bluetooth - MIT App Inventor Help - MIT App Inventor Community

Android 8 Oreo – Switch Access | AbilityNet

Sending data from arduino to app via bluetooth - MIT App Inventor Help - MIT App Inventor Community

Tela inicial proposta
Nome: Óculos Inteligentes

Elementos da interface:

Botão conectar ESP32.

Indicador de conexão Bluetooth.

Distância detectada em centímetros.

Indicador visual de proximidade.

Botão ativar/desativar voz.

Botão testar áudio.

Histórico das últimas detecções.

Lógica do aplicativo
O aplicativo deverá:

Procurar o dispositivo OCULOS_INTELIGENTES.

Conectar ao serviço BLE.

Habilitar notificações da característica TX.

Receber os dados separados por ponto e vírgula.

Interpretar a faixa de distância.

Utilizar o recurso TextToSpeech do Android.

Evitar repetir continuamente a mesma mensagem.

Exemplo:

ÓCULOS INTELIGENTES

Conectado
Distância detectada
85 cm
Obstáculo próximo
Mensagem de voz

"Cuidado! Obstáculo próximo."
Bluetooth BLE

Ativo

Leitura do sensor

Funcionando

Orientação por voz

Ativada

Tecnologia recomendada: Android Studio com Kotlin, Bluetooth LE e TextToSpeech. Também é possível criar uma primeira versão no MIT App Inventor utilizando um componente BLE compatível.

10. Etapas de desenvolvimento
Etapa 1 – Montagem eletrônica

Conectar ESP32, VL53L0X e alimentação. Testar a leitura pelo Monitor Serial.

Etapa 2 – Comunicação BLE

Configurar o ESP32 para transmitir a distância ao smartphone.

Etapa 3 – Aplicativo Android

Criar a conexão BLE e implementar a conversão de texto em voz.

Etapa 4 – Montagem nos óculos

Construir o suporte, organizar os fios e instalar a alimentação portátil.

Etapa 5 – Testes

Avaliar obstáculos, distâncias, estabilidade do Bluetooth e compreensão dos alertas.

Etapa 6 – Evolução

Implementar novos sensores e recursos de navegação.

11. Evoluções futuras – Óculos Inteligentes 2.0
NEO6MV2 New NEO-6M GPS Module NEO6MV2 with EEPROM for Arduino | Hi-Fi SAC Perú

GPS

Localização e orientação geográfica.
QMC5883L - external compass for DIY | Rotorama

Bússola eletrônica

Identificação da direção de deslocamento.
Adafruit VL53L1X Time of Flight Distance Sensor 30 to 4000mm STEMMA Q, 21,50 €

Sensores adicionais

Ampliação da cobertura de detecção.
MazeMap - Indoor Maps and Wayfinding

Navegação por voz

Orientações de percurso pelo celular.
Outras funcionalidades possíveis:

Identificação de objetos por inteligência artificial.

Reconhecimento de placas e textos.

Leitura de documentos.

Reconhecimento de semáforos.

Orientação por GPS.

Alertas de obstáculos em diferentes direções.

12. Testes e validação
Prepare uma pista de testes com objetos em diferentes distâncias.

Teste

Distância

Resultado esperado

1

200 cm

Atenção

2

150 cm

Atenção

3

90 cm

Cuidado

4

40 cm

Pare

5

Sem objeto no alcance

Nenhum obstáculo detectado

Registre:

Distância real e distância medida.

Tempo entre detecção e alerta.

Qualidade da comunicação Bluetooth.

Clareza das mensagens de voz.

Autonomia da bateria.

Importante: o VL53L0X possui campo de visão limitado e pode não detectar todos os obstáculos, especialmente os laterais, suspensos ou muito absorventes. Este protótipo é experimental e não deve substituir bengala, cão-guia ou outros recursos de mobilidade e orientação.

13. Resultado esperado
Smart Glasses With Arduino at Tammy Pough blog

Ao finalizar o protótipo, teremos:

Óculos com sensor laser integrado.

ESP32 realizando o processamento.

Comunicação BLE com Android.

Alertas de voz em português.

Sistema portátil e recarregável.

Estrutura preparada para futuras funcionalidades de inteligência artificial.

14. Próxima fase: construção física
Para avançarmos sem incompatibilidades, vamos manter a configuração do primeiro protótipo já definida: ESP32 DevKit V1, um VL53L0X, Android e alertas por voz nos fones Bluetooth.

Definição da próxima etapa de construção

1. Plataforma do aplicativo





