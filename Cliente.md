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

