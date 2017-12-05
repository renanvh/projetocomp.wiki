# Estação Meet


O projeto Estação Meet é uma mini estação meteorológica para monitorar qualquer ambiente. Utiliza de sensores para realizar a coleta sobre informações do ambiente e realiza o armazenamento dessas informações via envio para uma página web utilizando um Ethernet Shield Arduino. Com ela é possível acompanhar seus sensores de qualquer computador com acesso a Internet.


A organização do projeto é dividida em duas partes principais, são elas:
* Código do arduino, utilizado para realizar as funções de coleta de informações dos sensores, os sensores utilizados foram, um sensor de luminosidade e um sensor de temperatura, e enviar para uma página web utilizando um Ethernet Shield Arduino.
* Aplicação Java para realizar a coleta e desserialização dos dados coletados, para então serem persistindo no banco de dados.


Para o entendimento deste projeto é importante ter o conhecimento das seguintes linguagens de programação bem como as seguintes ferramentas:
* Linguagem de Programação _C_ (Arduino), _Java_ (Para implementação da comunicação e persistência dos dados);
* [Arduino IDE](https://www.arduino.cc/en/main/software)
* [MySQL](https://www.mysql.com/): Sistema gerenciador de banco de dados relacional de código aberto.


O código pode ser encontrado no seguinte repositório: www.github.com/renanvh/projetocomp


## Componentes Físicos
Para a realização deste projeto foram utilizados os seguintes materiais:
* 01 - Arduino UNO.
* 01 - Sensor de temperatura.
* 01 - Sensor de luminosidade.
* 01 - Ethernet Shield Arduino Wiznet W5100
* 01 - Hub (agradecimento especial para o Geazzy)
* 3 cabos de rede.
* Vários Jumpers.


A instalação dos componentes foi realizada seguindo:
### Sensor de luminosidade
O sensor de luminosidade é responsável por monitorar a luminosidade do ambiente.

![Exemplo Sensor de luminosidade](https://s3-sa-east-1.amazonaws.com/multilogica-files/Modulo_Sensor_de_Luz_com_LDR_e_LEDs_sequenciais_Exemplo.jpg)

### Sensor de temperatura
O sensor de temperatura é utilizado para monitorar a temperatura do ambiente.

![Exemplo Sensor de temperatura](https://ferpinheiro.files.wordpress.com/2011/09/untitled-sketch_bb2.jpg)


### Ethernet Shield Arduino
O Ethernet Shield Arduino é utilizado para serializar as informações coletadas pelos monitores de sensor e luminosidade, e disponibilizá-las em uma página web.

![Ethernet Shield Arduino](https://www.filipeflop.com/wp-content/uploads/2017/07/1000701-1-300x300.jpg)

### HUB
O HUB é utilizado para criar uma rede entre o Ethernet Shield Arduino e o computador que irá coletar e armazenar os dados monitorados pelos sensores de luminosidade e temperatura.

![HUB](http://images.tcdn.com.br/img/img_prod/494653/hub_encore_8_portas_10_100_enh908_nwy_246_2_20170204040928.jpg)

Para criar a rede utilizando o HUB, um lado de todos os 3 cabos de rede deve ser ligado ao HUB, sendo 1 ligado ao ponto que permite a conexão com a Internet, outro ligado ao Ethernet Shield Arduino, e outro ligado ao computador que estará rodando o código Java para coletar os dados dos sensores.

### Jumpers
Os jumpers são utilizados para realizar a ligação entre os componentes utilizados e o arduino.

![Jumpers](http://img.dxcdn.com/productimages/sku_146935_1.jpg)

### Foto final do projeto
Foto final de como ficou organizado o projeto

![fotoprojeto](https://i.imgur.com/1BWteG4.jpg)


***

## Código do Arduino


### Configuração e criação do servidor Ethernet Shield

``` C
Configuração e criação do servidor Ethernet Shield
{
// mac que sera utilizado pelo Ethernet Shield - qualquer mac pode ser especificado
byte mac[] = { 0xDE, 0xAD, 0xBE, 0xEF, 0xFE, 0xED };  
// endereço IP que sera utilizado pelo Ethernet Shield - IP valido na rede
byte ip[] = { 172, 16, 1, 100 };    
// gateway da rede que o Ethernet Shield sera ligado
byte gateway[] = {172, 16, 1, 65 };
// mascara da rede que o Ethernet Shield sera ligado
byte subnet[] = { 255, 255, 255, 0 };
// cria o servidor do Ethernet Shield
// 80 porta que sera utilizada pelo Ethernet Shield
EthernetServer server = EthernetServer(80); 
}
```
### Inicialização dos serviços

``` C
void setup()
{
  // inicia as comunicações em serie
  Serial.begin(9600);
  
  // inicializa o servidor do ethenet shield
  Ethernet.begin(mac, ip, gateway, subnet);

  // espera as conexoes ao ethernet shield
  server.begin();
}
```

### Loop
A função _loop()_ integra todas as outras funções. Ela fica executando infinitamente, e é nela que ocorre a seleção das ações a serem realizadas, tanto automáticas quanto solicitadas por usuários.
``` C
void loop() {
  // verifica se o cliente conectou ao servidor Ethernet Shield
  EthernetClient client = server.available();
  
 if (client){
    while (client.connected()){
      if (client.available()){
       // monitora os valores coletados pelos sensores de temperatura e luminosidade
        valorTemp = analogRead(analogPin_temp);
        valorLumi = analogRead(analogPin_lumi);
        Serial.print(valorTemp);
        Serial.print("-");
        Serial.println(valorLumi);
        
      // cria uma string com "valortempetura - valorlumisodade"
        String teste = String(valorTemp) + String("-") +String(valorLumi);
      // cria o vetor para ser enviado pelo Ethernet Shield
        char enviar[255];
      // salva a string no vetor que sera enviado
        teste.toCharArray(enviar,255);
      // envia os dados via Ethernet Shield para uma pagina web
        client.write(enviar);
        
        client.flush();
        delay(10000);
      }  
    }
    delay(1);
    client.stop();
  }
}
``` 

***
## Aplicação Java

A aplicação em _Java_ realiza a parte de conexão entre o banco de dados e coleta dos dados monitorados pelos sensores e disponiblizados pelo Ethenet Shield Arduino. 
Para a persistência utilizamos o _Java Persistence API_ (ou simplesmente JPA), que é uma API que descreve uma interface comum para frameworks de persistência de dados.
* Para fazer isso primeiro criamos nosso schema:

![schema](https://i.imgur.com/JTxZWGZ.png)

* Depois disso exportamos o schema para o Java e utilizamos o JPA, foi a API que mapeou todas as entidades do banco para a aplicação no pacote _Entidades_:

![Entidades](https://i.imgur.com/7YTdUBC.png)

E o código JAVA para realizar a coleta e armazenamento ficou assim:

``` JAVA
...
public class Main {

    /**
     * @param args the command line arguments
     * @throws java.io.IOException
     */
    static DAOSensor daoSensor = new DAOSensor();
    static DAOTipoSensor daoTipoSensor = new DAOTipoSensor();
    static DAOColetaDados daoColetor = new DAOColetaDados();
    static int controllerBD = 1;

    public static void main(String[] args) throws IOException {

        //Inicializando conexão com o arduino
        Socket s = new Socket("172.16.1.100", 80);
        // cria um DataOutputStrea e um DataInputStream para permitir que um aplicativo leia ou escreva
        // tipos de dados Java primitivos de um fluxo de entrada
        DataOutputStream out = new DataOutputStream(s.getOutputStream());
        DataInputStream in = new DataInputStream(s.getInputStream());

        try {
            //Criando e inserindo os tipos de sensores
            TipoSensor sensorTemp = new TipoSensor(1, "Sensor de temperatura LM35", 0, 1000);
            TipoSensor sensorLum = new TipoSensor(2, "P7 - Sensor de Luminosidade", 0, 1000);

            daoTipoSensor.inserir(sensorTemp);
            daoTipoSensor.inserir(sensorLum);

            /*-------------------------------------------------*/
            //Criando e inserindo os sensores
            Sensor temperatura = new Sensor(1, "LM35", "Celsius", "medir a temperatura do ambiente", true);
            temperatura.setTipoSensorIdTipoSensor(daoTipoSensor.obter(1));
            Sensor luminosidade = new Sensor(2, "P7 - Sensor de Luminosidade", "Lumens", "medir a luminosidade do ambiente", true);
            luminosidade.setTipoSensorIdTipoSensor(daoTipoSensor.obter(2));

            daoSensor.inserir(temperatura);
            daoSensor.inserir(luminosidade);

        } catch (Exception ex) {
            System.out.println("Data Already Persisted");
        }
        /*-------------------------------------------------*/

        //Mensagem para iniciar o envio de mensagens
        String a = "funciona ai desgraça";

        out.writeUTF(a);

        System.out.println("Inicializando a leitura");
        byte[] buffer = new byte[255];

        while (true) {

            int retorno = in.read(buffer);

            String x = new String(buffer);
            String splitter[] = x.split("-");
            String valorTemp = splitter[0];
            String valorLumi = splitter[1];

            System.out.println("valor temp: " + valorTemp);
            System.out.println("valor lumi: " + valorLumi);
            System.out.println("valor controler: " + controllerBD);
            ColetaDados coletaTemp = new ColetaDados(controllerBD);
            coletaTemp.setSensorIdSensor(daoSensor.obter(1));
            System.out.println("size: "+valorTemp.length());
            coletaTemp.setDadoColeta(new String(valorTemp));
            
            //inserindo no banco
            daoColetor.inserir(coletaTemp);
            controllerBD++;

            ColetaDados coletaLumi = new ColetaDados(controllerBD);
            coletaLumi.setSensorIdSensor(daoSensor.obter(2));
            coletaLumi.setDadoColeta(new String(valorLumi));
            
            //inserindo no banco
            daoColetor.inserir(coletaLumi);
            controllerBD++;
        }
    }
}
```