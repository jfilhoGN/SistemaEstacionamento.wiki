O sistema cliente tem como objetivo mostrar para o cliente por meio de acesso online quais vagas estão livres no estacionamento, seu funcionamento consiste que quando o usuário acessar a pagina do estacionamento este poderá ver na cor verde se a vaga livre e vermelho se a vaga está ocupada. Abaixo segue como é o funcionamento do sistema cliente.

![Sistema Cliente](http://imageshack.com/a/img923/8049/cwCZVa.png)

Para o desenvolvimento da plataforma cliente utilizamos a ferramenta [Flask](http://flask.pocoo.org/), é uma ferramenta em Python e tem como objetivo criar *webservices* de uma maneira fácil e com poucas linhas de código. O desenvolvimento da plataforma cliente foi feito em dois passos, primeiro o *webservice* e depois a pagina (*front-end*) que será acessada pelo usuário. Os dois códigos estão apresentados respectivamente nos seguintes endereços, [WebService](https://github.com/jfilhoGN/SistemaEstacionamento/blob/master/web.py) e [Front-end](https://github.com/jfilhoGN/SistemaEstacionamento/blob/master/templates/index.html)

## Desenvolvimento do WebService

Essas primeiras linhas de código tem respeito as importações que devem ser feitas para que o código funcione, são importações da ferramenta *Flask* e também importação para conexão entre o *flask* e o *MySQL* que é o banco de dados que estamos realizando.

```python
import flask, MySQLdb, time
from flask_mysqldb import MySQL
from flask import Flask, render_template, request, jsonify, redirect, url_for, send_from_directory
```
Após as importações é realizado primeiramente as configurações de conexão com o banco de dados, aqui o nosso *MySQL*, é especificado o host, usuário, senha do usuário do banco e o nome do banco de dados que será efetivado a conexão. A configuração ```app.config['TEMPLATES_AUTO_RELOAD'] = True``` é uma opção para o que o código toda vez que for salvo o desenvolvedor não precise realizar o cancelamento do programa e abri-lo novamente. Na função ```app.run``` especifica o endereço que o usuário tem que acessar, também a porta aqui inicializada na porta 5000.

```python
app = Flask(__name__)
mysql = MySQL(app)
app.config['MYSQL_HOST'] = 'localhost'
app.config['MYSQL_USER'] = 'root'
app.config['MYSQL_PASSWORD'] = 'asafaster'
app.config['MYSQL_DB'] = 'SistemaEstacionamento'
app.config['TEMPLATES_AUTO_RELOAD'] = True

[..code...]

if __name__ == '__main__':
	app.run(
    host="localhost",
    port=int("5000"),
    debug=True
	)
```
Inicializado o endereço e a porta que será usado pelo cliente, configuramos os caminhos que o programa tem que satisfazer o usuário, como a aplicação cliente tem como objetivo somente mostrar para o cliente as vagas livres e ocupados, escolhemos apresentar na página principal, caso haja outras páginas, deve-se criar funções que atendam as páginas subsequentes.

Primeiro marcamos com uma anotação que esta função será utilizado como a padrão ou raiz (*/*), e que será aceito método *GET* na pagina, então quando o usuário digitar ```http://localhost:5000/```, o programa realizara uma conexão com o banco de dados e será realizado um *select* para ver quais vagas estão ocupadas e livres no momento do acesso, para ser demonstrado para o usuário de uma maneira intuitiva é usado o método ```render_template``` que retorna para o cliente uma pagina intuitiva, esta pagina é apresentado na primeira figura da Wiki Cliente. Contudo esta pagina também deve ser criado pelo desenvolvedor, abaixo estaremos explicando como foi realizado a página em html.

```python
@app.route('/', methods = ['GET'])
def index():
	cur = mysql.connection.cursor()
	cur.execute("SELECT nomeVaga, ocupada from Vaga")
	data = cur.fetchall()
	return render_template('index.html', data = data)
```

A partir da função *render_template()* realizamos a chamada para apresentação de um *front-end* para o cliente. Este *front-end* foi feito em *HTML* de uma forma simples para melhor entendimento do funcionamento da parte cliente. No desenvolvimento da parte cliente em *HTML*, a parte mais importante é a criação da tabela que simula as vagas, e o código em *PHP* que varre a seleção feita na parte do *webservices* e aplica sobre o *HTML*

```html
<!DOCTYPE HTML>
<html>
	<head>
		
		<title>Sistema de Gestão de Estacionamento</title>
		<meta charset="utf-8" />
		<meta name="viewport" content="width=device-width, initial-scale=1" />
		<!--[if lte IE 8]><script src="assets/js/ie/html5shiv.js"></script><![endif]-->
		<link rel="stylesheet" href="assets/css/main.css" />
		<!--[if lte IE 8]><link rel="stylesheet" href="assets/css/ie8.css" /><![endif]-->
		<!--[if lte IE 9]><link rel="stylesheet" href="assets/css/ie9.css" /><![endif]-->
[...code...]

       </head>
	<body>
		<h1>Sistema de Gestão de Estacionamento</h1>
		<table id="table_id"  border="1" cellpadding="5" cellspacing="5">
			{% for row in data %}
			    <tr>
			    {% for d in row %}
			        <td id="tabela" class="y_n">{{ d }}</td>
			    {% endfor %}
			    </tr>
			{% endfor %} 
			</table>
			<p id="demo"></p>

[...code...]
            </body>

</html>
```
Já a parte em *Javascript* consiste de dois scripts, sendo o primeiro apresentado que aplica a cor vermelha e verde nos valores 0 e 1, respectivamente dizendo que 0 está livre e assim a cor verde e 1 que está ocupado assim sendo a cor vermelha.

O segundo script realiza chamadas coletando o horário dessa chamada e realizando novamente esta chamada a cada 20 segundos, desta forma obrigando a página atualizar a cada 20 segundos, deixando para o cliente um aviso de quando a página está atualiza e também se há vagas no estacionamento.

```javascript 
<script type="text/javascript" src="https://ajax.googleapis.com/ajax/libs/jquery/1.4.4/jquery.js"></script>
		<script type="text/javascript">
			$(document).ready(function(){
			    $('#table_id td.y_n').each(function(){
			        if ($(this).text() == '0') {
			            $(this).css('background-color','#09FF00');
			        }
			        else if ($(this).text() == '1') {
			            $(this).css('background-color','#FF0000');
			        }
			        else{
			        	$(this).css('background-color','#BFBFBF');
			        }
			    });
			});
		</script>
[...code...]
<script type="text/javascript" src="http://www.datejs.com/build/date.js"></script>
		<script>
		     var time = new Date().getTime();
		     $(document.body).bind("mousemove keypress", function(e) {
		         time = new Date().getTime();
		     });
		     function refresh() {
		         if(new Date().getTime() - time >= 10000) 
		             window.location.reload(true);
		         else 
		             setTimeout(refresh, 10000);
		     }
		    document.getElementById("demo").innerHTML = "Atualizado por último em: " + (new Date().toString("hh:mm:ss tt"));
		     setTimeout(refresh, 10000);
		</script>
```

**[Conhecendo a parte Física do Projeto](https://github.com/jfilhoGN/SistemaEstacionamento/wiki/F%C3%ADsica)**