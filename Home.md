# Estação Meet


O projeto Estação Meet é uma mini estação metereologica para monitorar qualquer ambiente. Utiliza de sensores para realizar a coleta sobre informações do ambiente e realiza o armazenamento dessas infomações via envio para uma página web utilizando um Ethernet Shield Arduino. Com ela é possivel acompanhar seus sensores de qualquer computador com acesso a Internet.


A organização do projeto é dividida em duas partes principais, são elas:
* Codigo do arduino, utilizado para realizar as funções de coleta de informações dos sensores, os sensores utilizados foram, um sensor de luminosidade e um sensor de temperatura, e enviar para uma página web utilizando um Ethernet Shield Arduino.
* Aplicação Java para realizar a coleta e desserialização dos dados coletados, para então serem persistindo no banco de dados.


Para o entendimento deste projeto é importante ter o conhecimento das seguintes linguagens de programação bem como as seguintes ferramentas:
* Linguagem de Programação _C_ (Arduino), _Java_ (Para implementação da comunicação e persistencia dos dados);
* [Arduino IDE](https://www.arduino.cc/en/main/software)
* [MySQL](https://www.mysql.com/): Sistema gerenciador de banco de dados relacional de código aberto.


O código pode ser encontrado no seguinte repositório: www.github.com/renanvh/projetocomp


## Componentes Fisicos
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
O sensor de luminosidade é responsavel por monitorar a lumininosidade do ambiente.

![Exemplo Sensor de luminosidade](https://s3-sa-east-1.amazonaws.com/multilogica-files/Modulo_Sensor_de_Luz_com_LDR_e_LEDs_sequenciais_Exemplo.jpg)

### Sensor de temperatura
O sensor de temperatura é utilizado para monitorar a temperatura do ambiente.

![Exemplo Sensor de temperatura](https://ferpinheiro.files.wordpress.com/2011/09/untitled-sketch_bb2.jpg)


### Ethernet Shield Arduino
O Ethernet Shield Arduino é utilizado para serializar as informações coletadas pelos monitores de sensor e luminosidade, e disponibiliza-las em uma página web.

![Ethernet Shield Arduino](https://www.filipeflop.com/wp-content/uploads/2017/07/1000701-1-300x300.jpg)

### HUB
O HUB é utilizado para criar uma rede entre o Ethernet Shield Arduino e o cmputador que irá coletar e armazenar os dados monitorados pelos sensores de luminosidade e temperatura.

![HUB](http://images.tcdn.com.br/img/img_prod/494653/hub_encore_8_portas_10_100_enh908_nwy_246_2_20170204040928.jpg)

Para criar a rede utilizando o HUB, um lado de todos os 3 cabos de rede deve ser ligado ao HUB, sendo 1 ligado ao ponto que permite a conexao com a Internet, outro ligado ao Ethernet Shield Arduino, e outro ligado ao computador que estara rodando o código Java para coletar os dados dos sensores.

### Jumpers
Os jumpers são utilizados para realizar a ligação entre os componentes utilizados e o arduino.

![Jumpers](http://img.dxcdn.com/productimages/sku_146935_1.jpg)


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

## Aplicação web

A aplicação web é utilizada para a visualização dos valores dos sensores do ambiente para o usuário. Deste modo, pode-se analisar todo estado atual da sua planta e por meio da aplicação tomar as medidas que desejar, por exemplo, ligar a luz ou irrigar a planta.  
A aplicação está dividida em duas seções, a primeira reservada para o monitoramento da planta, a segunda reservada para o histórico.

### Seção de Monitoramento
Nesta seção, cada elemento maior representa a última leitura de cada sensor. Os botões menores representam as ações que os usuários podem tomar.

![Monitoramento](https://scontent.fbfh2-1.fna.fbcdn.net/v/t34.0-12/24726837_1339413876169130_1643680035_n.png?oh=d17acb12719e3eaf2974ae251d05954a&oe=5A26A647)


### Seção de Histórico
Nesta seção, cada elemento da tabela representa informações diferentes referentes a um dia de monitoramento da estufa. O primeiro campo é apenas um registro do número para poder ordenar a tabela. O segundo é referente a data em que foram feitas aquelas leituras. O terceiro e o quarto campo são referentes a temperatura máxima e mínima daquele dia. O quinto campo é referente a média da umidade do solo daquele dia. O sexto e último campo é referente a média da umidade do ar naquele dia. 

![Histórico](https://scontent.fbfh2-1.fna.fbcdn.net/v/t35.0-12/24623708_1339465039497347_239274119_o.png?oh=0edf2150edaefcb58867b32eb0cfdd4d&oe=5A270E14) 

### XAMPP
A aplicação web esta em um servidor local criado com o XAMPP. Este [Tutorial](http://webdevacademy.com.br/tutoriais/instalar-configurar-servidor-local/) ensina a configurar seu próprio servidor.

### PHP
Para fazer o processamento dos dados, e manipular os campos da página utilizamos _php_, como mostra o trecho de código:


``` php
  $servername = "localhost:3306";
  $username = "root";
  $password = "root";
  $db = "estufa";
  $conn = mysqli_connect($servername, $username, $password, $db);
  if (!$conn) {
     die("Connection failed: " . mysqli_connect_error());
  }
  $sql = "SELECT max(a1.valor),min(a1.valor),avg(a2.valor),avg(a3.valor), a1.data_leitura from estufa.leitura a1, estufa.leitura a2, estufa.leitura a3  where a1.sensor_id_sensor = 1 and a2.sensor_id_sensor = 2 and a3.sensor_id_sensor = 3 and a1.data_leitura = a2.data_leitura and a1.data_leitura = a3.data_leitura group by a1.data_leitura;";
  $result =mysqli_query($conn, $sql);
  $result =mysqli_query($conn, $sql); 
  if (mysqli_num_rows($result) > 0) {
    // output data of each row
    $i = 0;
    while($row = mysqli_fetch_assoc($result)) {
       if((intval($i)%2)==0){
          echo "<tr class=\"odd\">";
          echo " <td class=\"col-md-2\">". $i."</td>";
          echo " <td class=\"col-md-2\">". (new DateTime($row["data_leitura"]))->format('Y-m-d')."</td>";
          echo " <td class=\"col-md-2\">". $row["max(a1.valor)"]."</td>";
          echo " <td class=\"col-md-2\">". $row["min(a1.valor)"]."</td>";
          echo " <td class=\"col-md-2\">".$row["avg(a3.valor)"]."</td>";
          echo " <td class=\"col-md-2\">".$row["avg(a2.valor)"]."</td>";
          echo "</tr>";
        }else{
          echo "<tr class=\"even\">";
          echo " <td class=\"col-md-2\">". $i."</td>";
          echo " <td class=\"col-md-2\">". (new DateTime($row["data_leitura"]))->format('Y-m-d')."</td>";
          echo " <td class=\"col-md-2\">". $row["max(a1.valor)"]."</td>";
          echo " <td class=\"col-md-2\">". $row["min(a1.valor)"]."</td>";
          echo " <td class=\"col-md-2\">".$row["avg(a3.valor)"]."</td>";
          echo " <td class=\"col-md-2\">".$row["avg(a2.valor)"]."</td>";
          echo "</tr>";
      	}
        $i = $i +1;
	}
	}
	else {
    echo "0 results";
}
mysqli_close($conn);
?>
```


### Bootstrap

Para a estilização da aplicação utilizamos o [_Bootstrap_](https://getbootstrap.com/), que é responsável pela parte de posicionar e redimensionar as grades e o alinhamento das coisas dispostas na página.


***


## Aplicação Java

A aplicação em _Java_ realiza a parte de conexão entre o banco de dados e o Arduino, e também faz a conexão entre a aplicação web e o Arduino. 
Para a persistência utilizamos o _Java Persistence API_ (ou simplesmente JPA), que é uma API que descreve uma interface comum para frameworks de persistência de dados.
* Para fazer isso primeiro criamos nosso schema:

![schema](https://scontent.fbfh2-1.fna.fbcdn.net/v/t34.0-12/24337579_1339496712827513_584879539_n.png?oh=4af54eee53b97d3299b169a696a7554b&oe=5A26B340)

* Depois disso exportamos o schema para o Java e utilizamos o JPA, foi a API que mapeou todas as entidades do banco para a aplicação no pacote _Entidades_:

![Entidades](https://scontent.fbfh2-1.fna.fbcdn.net/v/t34.0-12/24581088_1339499539493897_590675750_n.png?oh=d281942ca59b7f0e1cfa04bd0761235f&oe=5A26AFCD)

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