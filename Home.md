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

O código das entidades ficou assim: 
``` JAVA
...
@Entity
@Table(name = "acao")
@NamedQueries({
    @NamedQuery(name = "Acao.findAll", query = "SELECT a FROM Acao a")})
public class Acao implements Serializable {

    private static final long serialVersionUID = 1L;
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Basic(optional = false)
    @Column(name = "idacao")
    private Integer idacao;
    @Column(name = "acao")
    private Integer acao;

    public Acao() {
    }

    @Override
    public String toString() {
        return "Entidade.Acao[ idacao=" + idacao + " ]";
    }
   ... 
}
``` 

* Depois disso, criamos os DAOs (Data Acces Object), para fazer a persistência das entidades que tinham sido geradas. Foi criado uma classe DAOGenerico e uma classe específica para cada entidade:

![DAOs](https://scontent.fbfh2-1.fna.fbcdn.net/v/t34.0-12/24726922_1339499542827230_1869732202_n.png?oh=18bf58cc5965b4a5d8a5e3ce13935ab0&oe=5A270175) 

O código em java da classe _DAOGenerico_ ficou assim:

``` JAVA
...

public class DAOGenerico<T> {

    public static EntityManager em = Persistence.createEntityManagerFactory("UP").createEntityManager();
    private Class clazz;

    public DAOGenerico(Class clazz) {
        this.clazz = clazz;
    }

    public void inserir(T e) {
        em.getTransaction().begin();
        em.persist(e);
        em.getTransaction().commit();
    }

    public void atualizar(T e) {
        em.getTransaction().begin();
        em.merge(e);
        em.getTransaction().commit();
    }

    public void remover(T e) {
        em.getTransaction().begin();
        em.remove(e);
        em.getTransaction().commit();
    }

   ...
}


```

* Por fim foi feita a ligação entre a aplicação e o Arduino, com a classe _AcessaArduino_: 

![Acessa](https://scontent.fbfh2-1.fna.fbcdn.net/v/t34.0-12/24581074_1339510622826122_1636073521_n.png?oh=669d2e19039f37e49cfefb3626b1d030&oe=5A26DFFE)

O código da classe _AcessaArduino_ ficou assim: 

``` JAVA
...
public class AcessaArduino extends Observable implements SerialPortEventListener {

    private String portaSelecionada;
    private String tempString = "";
    SerialPort serialPort;
    /**
     * The port we're normally going to use.
     */
    private static final String PORT_NAMES[] = {
        // Mac OS X
        "serial-A9007UX1",
        //linux
        "/dev/tty/usb", "/dev/ttyUSB0", "/dev/ttyUSB1", "/dev/ttyUSB2", "/dev/ttyACM0", "/dev/ttyACM1",
        "/dev/ttyACM2", "/dev/ttyACM3", "/dev/ttyACM4", "/dev/ttyACM5", "/dev/ttyACM6",
        // windows
        "COM3", "COM4", "COM5", "COM6", "COM7", "COM8", "COM9", "COM10", "COM11", "COM12", "COM13"
    };
    /**
     * Buffered input stream from the port
     */
    private BufferedReader input;
    /**
     * The output stream to the port
     */
    private OutputStream output;
    /**
     * Milliseconds to block while waiting for port open
     */
    private static final int TIME_OUT = 2000;
    /**
     * Default bits per second for COM port.
     */
    private static final int DATA_RATE = 9600;

  
    public String getDadosArduino() {
        return tempString;
    }

    public void setDataToArduino(SerialPort portaDeComunicacao, String valor) {
        try {
            output.write(valor.getBytes());
        } catch (Exception e) {
            System.out.println(e.getMessage());
        }
    }

   ...

}



```


* O sistema fica executando esperando para receber ou enviar dados, sejam eles do banco para o Arduino ou da Aplicação WEB para o arduino:
``` JAVA
public static void main(String[] args) {
    System.out.println("Só chora manu, se nao tiver até amanha de tarde");
}

```