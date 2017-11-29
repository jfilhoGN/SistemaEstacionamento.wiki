Para o desenvolvimento da parte física do projeto, foi utilizado dos seguintes componentes:

* 1 Microcontrolador Arduino (Uno ou Mega);
* 2 sensores ultrassônicos (HC-SR04);
* 2 Leds;
* 2 resistores de 300 Ohm;
* +10 Jumpers.  

![Arduino UNO](http://www.hobbytronics.co.uk/image/cache/data/arduino/arduino-uno-r3-500x500.jpg)
![Ultrassonico HC-SR04](https://pandoralab.com.br/wp-content/uploads/2016/08/Modulo-HC-SR04-Pinagem.jpg)
![LEDs](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e8/LEDs.jpg/1200px-LEDs.jpg)
![Resistor](https://http2.mlstatic.com/S_697201-MLB20302714342_052015-O.jpg)
![Jumpers](https://vetco.net/spree/products/53737/original/VUPN7079.jpg)

**OBS:** Deve-se lembrar que este projeto é para uma disciplina do curso de Ciência da Computação, para se realizar um projeto real deve-se utilizar o número de sensores bem como de Leds para o número exato de vagas no estacionamento.

Após o conhecimento do microcontrolador bem como os sensores que serão utilizados vamos aprender como realiza as conexões, para uma melhor aprendizado será ensinado a conexão de cada sensor, no final estaremos demonstrando uma imagem com o projeto em funcionamento.

## Conexão dos sensores ultrassônicos.

O Sensor Ultrassônico HC-SR04 é um componente muito comum em projetos com Arduino, e permite que você faça leituras de distâncias entre 2 cm e 4 metros, com precisão de 3 mm. Pode ser utilizado simplesmente para medir a distância entre o sensor e um objeto, como para acionar portas do microcontrolador, desviar um robô de obstáculos, acionar alarmes, etc.

A ligação do sensor ao Arduino no nosso programa vai utilizar, além dos pinos de alimentação, os pinos digitais 4 para o Trigger, e 5 para o Echo. A alimentação será feita pelo pino 5V do Arduino:

![Conexão ultrassônico](https://www.filipeflop.com/wp-content/uploads/2011/07/Arduino_HC_SR04_bb.png)

Após a conexão dos sensores ultrassônicos fizemos a conexão dos LEDs que estarão juntos com cada sensor, desta forma quando a vaga estiver ocupada esta LED ficará acesa. 

## Conexão LED e Arduino

O exemplo mais simples para iniciar a programação do Arduino, que pode ser considerado como o conhecido “Hello World” das linguagens de programação, consiste em acionar um LED através de uma saída digital. A figura abaixo exemplifica esta ligação entre o LED e o Arduino.

![LED + Arduino](https://fbseletronica.files.wordpress.com/2013/07/led_arduino2.png)

Com as ligações realizadas, vamos aprender como realizamos a programação e a união entre o sensor e o led bem como a lógica para realizar a visualização se a vaga está ou não ocupada.

## Programação

Todo o código criado para o desenvolvimento da parte física esta no seguinte endereço do [GitHub](https://github.com/jfilhoGN/SistemaEstacionamento/blob/master/fisica_arduino/ultrassonico.ino), para desenvolvermos utilizamos o editor de texto Arduino IDE. Abaixo estaremos explicando partes do código para melhor aprendizado.

Primeiramente foi incluído a biblioteca *Ultrasonic.h*, está biblioteca é utilizada para realizar o desenvolvimento de uma maneira mais fácil sobre o sensor ultrassônico, sem esta biblioteca você deve realizar a implementação dos valores recebidos e a frequência que será recebido, tornando a programação um pouco cansativa e de nível mais avançado. A biblioteca se encontra completa no endereço do [GitHub](https://github.com/jfilhoGN/SistemaEstacionamento/blob/master/fisica_arduino/Ultrasonic.h) deste projeto.

As linhas subsequentes são de inicialização do sensor ultrassônico, os primeiros ```#define ``` especificam em qual porta do arduino se encontra conectado o respectivo pino do sensor ultrassônico. Em nosso projeto por exemplo o primeiro sensor tinha conectado o pino *echo* na porta 24 do arduino, bem como o pino *trigger* se encontra conectado na porta 25 do arduino, o mesmo ocorre para o segundo sensor. Caso não esteja lembrado esses pinos são mostrados na imagem onde ensinamos a conexão entre os sensores ultrassônicos e o arduino. Após a inicialização dos pinos foi inicializado os sensores, também foi criado duas variáveis *boolean* que irão nos dizer se o sensor está ativo (True) ou não (False).  

```c++
#include <Ultrasonic.h>
 
//Define os pinos para o trigger e echo
#define pino_trigger 25
#define pino_echo 24
#define pino_trigger_1 28
#define pino_echo_1 29
 
//Inicializa o sensor nos pinos definidos acima
Ultrasonic ultrasonic(pino_trigger, pino_echo);
Ultrasonic ultrasonic2(pino_trigger_1, pino_echo_1);
bool sensor1 = false;
bool sensor2 = false; 
```

Com a inicialização do sensor ultrassônico, também inicializamos os LEDS nas portas 10 e 11 respectivamente, o valor *OUTPUT* significa que será de saída, dessa forma o LED estará ligando.

```c++
void setup()
{
  Serial.begin(9600);
  pinMode(10,OUTPUT);
  pinMode(11,OUTPUT);
}
```

O restante do código representa o *loop* que é a execução do programa em nosso microcontrolador. Primeiro declaramos duas variáveis que estarão recebendo da biblioteca *Ultrasonic.h* a distância do objeto em milímetros, após isto serão realizados também pela biblioteca a conversão de milímetros para centímetros, sendo esse valor essencial para nosso projeto, pois calculamos se a vaga está ocupada se o objeto que aqui é o carro estiver a 10 centímetros do sensor. Após as conversões é feita a lógica dos dois sensores sendo que se o objeto estiver a menos de 10 centímetros do sensor e este não estiver sendo usado (false) então acendemos o LED através do parâmetro ```digitalWrite(10,HIGH);``` e assim toda a lógica acontece em caso o sensor estiver ativo (true) e a distância ser mais que 10 centímetros, então o LED é desligado. Esta lógica também é feita para o segundo sensor.

```c++
void loop()
{
  //Le as informacoes do sensor, em cm e pol
  float cmMsec, cmMsec2;
  long microsec = ultrasonic.timing();
  long microsec2 = ultrasonic2.timing();
  cmMsec = ultrasonic.convert(microsec, Ultrasonic::CM);
  cmMsec2 = ultrasonic2.convert(microsec2, Ultrasonic::CM);
  //Exibe informacoes no serial monitor
  //Sensor 1
  if(cmMsec < 10 && sensor1 == false){
    digitalWrite(10,HIGH);
    sensor1 = true;
    Serial.print("A2:");
    Serial.println(sensor1);
    Serial.print("A3:");
    Serial.println(sensor2);
  }
  else if(sensor1 == true && cmMsec > 10){
    digitalWrite(10,LOW);
    sensor1 = false;
    Serial.print("A2:");
    Serial.println(sensor1);
    Serial.print("A3:");
    Serial.println(sensor2);
  }
  //Sensor2
  if(cmMsec2 < 10 && sensor2 == false){
    digitalWrite(11,HIGH);
    sensor2 = true;
    Serial.print("A2:");
    Serial.println(sensor1);
    Serial.print("A3:");
    Serial.println(sensor2);
  }
  else if(sensor2 == true && cmMsec2 > 10){
    digitalWrite(11,LOW);
    sensor2 = false;
    Serial.print("A2:");
    Serial.println(sensor1);
    Serial.print("A3:");
    Serial.println(sensor2);
  }
  
  delay(1000);
}
```
Após toda a programação da parte física, compilamos este código no arduino que já está funcionando, contudo você deve estar se perguntando, como o cliente e o administrador sabem que a vaga está ocupada ou não?

Nosso arduino envia para um servidor local avisando que o sensor da respectiva vaga está ocupada, desta forma esse dado fica armazenado no banco de dados que popula o nosso sistema cliente e o sistema administrador.

Abaixo segue a imagem do protótipo final da parte física do estacionamento, como a maquete do estacionamento.

![Maquete](http://imageshack.com/a/img922/2345/BkdmXx.jpg)