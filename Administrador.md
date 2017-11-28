## Base de Dados.

Antes de criarmos o programa para nosso administrador do sistema de estacionamento, foi pensando em como seria formado nossa base de dados e também as tabelas e seus relacionamentos. Como é um sistema protótipo pensamos em duas tabelas sendo uma para armazenar o contexto da vagas (local da vaga, valor da vaga e se esta ocupada) juntamente com uma tabela que armazena valores relacionados a utilização da vaga sendo composta pelo horário de entrada do veículo e o horário de saída do veículo, utilizando esses valores de entrada e saída podemos calcular a renda diária que o estacionamento retorna para o administrador. Abaixo é apresentado as tabelas e a relação criada.

![Base de Dados](http://imageshack.com/a/img922/5573/lixQPH.png)

## Desenvolvimento da interface gráfica

A partir da criação da base de dados, criamos o ambiente  por meio da ferramenta [Python Tk](https://docs.python.org/2/library/tkinter.html), é uma ferramenta que cria interfaces gráficas (telas) de maneira simples e geométricas. Para que o desenvolvedor crie uma tela é necessário saber conceitos de dimensão 2D (X,Y).

A partir deste conhecimento criamos três telas que o administrador controle seu estacionamento. Para melhor aprendizado estaremos mostrando a tela criada juntamente com a parte do código que foi utilizada para criarmos esta tela, no final do tutorial também mostraremos a função que realiza a comunicação com o arduino. Todo o código do administrador se encontra no [GitHub](https://github.com/jfilhoGN/SistemaEstacionamento/blob/master/interface.py)

![Tela Inicial](https://i.imgur.com/j9kDagE.png)

Para uma melhor visualização criamos primeiro uma tela inicial, que apresenta o contexto do sistema, a princípio seria criado uma tela de login, onde o administrador colocaria o login e senha, esta versão ainda não conta com este requisito. Para se criar a tela visualizada acima realizamos a seguinte codificação.

```python
# !/usr/bin/python
#-*- encoding: utf-8 -*-
import time
from datetime import datetime
from Tkinter import *
from PIL import ImageTk, Image
import MySQLdb, tkMessageBox, serial, threading, tkFont

class Janela():
		def __init__ (self,toplevel):
			self.frame=Frame()		
			self.frame.pack()		
			self.fonte = tkFont.Font(family="", size=10)
			
			self.controle_id = 0
			self.controle_id_2 = 0
			self.container=Frame()
			self.container.pack()
			self.container.place(x=470, y=130)
			
			self.container1=Frame()
			self.container1.pack()
			self.container1.place(x=470, y=170)
		
			self.login=Button(self.container, text='Login', background="#B0AEAE",fg="black", command = self.tela_login)
			self.login['width']=10
			self.login.pack()		
			
			self.sair=Button(self.container1, text='Sair',background="#B0AEAE",fg="black", command = raiz.destroy)
			self.sair['width']=10
			self.sair.pack()

[...code...]

if __name__ == '__main__':
	#Inicialização da aplicação
	raiz=Tk()
	background_image= ImageTk.PhotoImage(Image.open("estacionamento.jpg")) 
	background_label = Label(raiz, image=background_image) 
	background_label.place(x=0, y=0, relwidth=1, relheight=1)
	Janela(raiz) 
	raiz.geometry('810x473')
	raiz.mainloop()

```

As primeiras linhas são de importação de todas as ferramentas e bibliotecas que serão utilizadas, entre essas a mais utilizada foram *Tkinter* para geração da interface gráfica e *MySQLdb* para conexão com o banco de dados *MySQL*. Com as importações devemos instanciar a ferramenta *Tkinter* utilizando o comando ```tk()```, desta forma a janela é criada com as dimensões enviadas na função ```raiz.geometry()```, e caso queira colocar uma imagem de fundo utiliza-se a função ```ImageTk.PhotoImage(Image.open("imagem.jpg")) ```. Com a criação da tela raiz, instanciamos a classe *Janela*, onde será desenvolvido toda nossa interface gráfica, sendo o método *manipulator* a configuração da primeira tela. 

O funcionamento do *Tkinter* funciona a partir de eventos, desta forma a partir de cada botão clicado é gerado uma nova tela ou um evento. No código pode-se visualizar que quando apertamos o botão *login* é gerado um evento que ativa a próxima tela que será apresentado a seguir.

![Tela de Gerenciamento](http://imageshack.com/a/img923/3320/EqodlE.png)

A tela gerenciamento é a principal de nosso programa, aqui está todas as opções que o administrador pode estar realizando que são adicionar uma vaga e atualizar a renda que o estacionamento gera, bem como atualizado automaticamente as vagas que estão ocupadas no momento. Seu funcionamento consiste da mesma forma que a tela inicial, contudo este apresenta mais funções. 

A primeira que pode ser visualizada são os *Label* que são os textos que serão escritos na tela, para se escrever é necessário criar um *grid* onde o texto será apresentado. Com a criação dos textos, criamos *Listboxs* que são locais que são utilizados para visualizar informações (diferentes do *input* que são de entradas), como são para visualizar informações então é realizado um *Select* no banco de dados que nos retorna em cada *listbox* o total de vagas, vagas ocupadas e renda diária. Para se atualizar automaticamente as vagas ocupadas criamos uma função denominada *refresh* que fica realizando chamadas no banco de dados a cada 1 segundo. Para não ficar muito carregado esta função criamos um botão que realiza também a atualização da renda diária, sendo que cada vez que o administrador clica no botão é atualizado a renda do estacionamento. Também na tela de login criamos uma *thread* que fica recebendo valores do arduino, esta função é denominada *leitura_arduino*.

```python
def tela_login(self):
			db = MySQLdb.connect(host="localhost",
                     user="root",
                     passwd="asafaster",
                     db="SistemaEstacionamento")

			self.login = Tk()
			self.t = threading.Thread(target=self.leitura_arduino)
			self.t.start()
			Button(self.login, text='Adicionar', background='#4E4E4E', command= self.tela_adicionar).grid(row=40, column = 10, sticky=W, pady=4)
			Button(self.login, text='Renda Diária', background='#4E4E4E', command= self.renda_diaria_tela).grid(row=40, column = 30, sticky=W, pady=4)

			Label(self.login, text='Total de Vagas', background='#B0AEAE', fg="black").grid(row=80)
			Label(self.login, text='Vagas Ocupadas', background='#B0AEAE', fg="black").grid(row=90)
			Label(self.login, text='Renda Diária  R$', background='#B0AEAE', fg="black").grid(row=100)

			#Fazer o Select de Vagas Ocupadas, numero de vagas total e renda diária
			cursor = db.cursor()
			cursor.execute("SELECT count(*) FROM Vaga")
			self.numlinhas = int(cursor.rowcount)
			lista_total_vagas = Listbox(self.login,width=10,height=1)
			lista_total_vagas.place(x=120,y=35)
			for x in range(0,self.numlinhas):
				row = cursor.fetchone()
				lista_total_vagas.insert(END,row[0])

			cursor.execute("SELECT count(*) from Vaga where ocupada = 1;")
			numlinhas = int(cursor.rowcount)
			self.lista_vagas_ocupadas = Listbox(self.login,width=10,height=1)
			self.lista_vagas_ocupadas.place(x=120,y=55)
			for x in range(0,numlinhas):
				row = cursor.fetchone()
				self.lista_vagas_ocupadas.insert(END,row[0])
			
			db.close()
			self.renda_diaria = 0
			self.lista_renda_diarias = Listbox(self.login,width=10,height=1)
			self.lista_renda_diarias.place(x=120,y=75)
			self.lista_renda_diarias.insert(END,self.renda_diaria)
			self.refresh()
			self.login.geometry('800x460')
			self.login.configure(background='#B0AEAE')
```
O método *refresh* tem como objetivo atualizar a lista de vagas ocupadas de nosso sistema Administrador, seu funcionamento consiste em primeiramente deletar todos os valores que estão na *Listbox* e depois realizar o procedimento de seleção e contagem de quantas vagas estão ocupadas e com esses valores é apresentado novamente na *Listbox*, uma função interessante que existe na biblioteca *Tkinter* é a *after*, o objetivo desta função é realizar dentro do laço principal do programa (*mainloop*) um novo laço que fica realizando a função de tempos em tempos, aqui em nosso programa de 1 e 1 segundo.

```python
		def refresh(self):
			db = MySQLdb.connect(host="localhost",
                     user="root",
                     passwd="asafaster",
                     db="SistemaEstacionamento")

			self.lista_vagas_ocupadas.delete(0,END)
			cursor = db.cursor()
			cursor.execute("SELECT count(*) from Vaga where ocupada = 1")
			numlinhas = int(cursor.rowcount)
			self.lista_vagas_ocupadas.place(x=120,y=55)
			for x in range(0,numlinhas):
				row = cursor.fetchone()
				self.lista_vagas_ocupadas.insert(END,row[0])
			db.close()
			self.login.after(1000,self.refresh)
```

Já o método *renda_diaria_tela()* tem como objetivo realizar a atualização e o cálculo da renda que o administrador do estacionamento terá com seu estacionamento. Para realizar esta conta realizamos uma seleção contando todas as vagas que foram utilizadas em um determinado mês, e a partir desta seleção é realizada a multiplicação pelo valor da vaga. Para que este método seja utilizado, na tela de gerenciamento o administrador deve clicar o botão *Renda Diária* e este retornara atualizado o lucro com o estacionamento.

```python
		def renda_diaria_tela(self):
			db = MySQLdb.connect(host="localhost",
                     user="root",
                     passwd="asafaster",
                     db="SistemaEstacionamento")
			hoje = datetime.now()
			cursor = db.cursor()
			cursor.execute("SELECT count(*) FROM UsoVaga WHERE MONTH(horarioEntrada) = %s AND DAY(horarioEntrada) = %s AND YEAR(horarioSaida) != 0000" ,(hoje.month, hoje.day))
			total = cursor.fetchall()
			self.renda_diaria = int(total[0][0])*4 
			self.lista_renda_diarias.delete(0,END)
			self.lista_renda_diarias = Listbox(self.login,width=10,height=1)
			self.lista_renda_diarias.place(x=120,y=75)
			self.lista_renda_diarias.insert(END,self.renda_diaria)
```

![Tela adicionar vagas](https://i.imgur.com/cZny44Z.png)

Continuando sobre as telas, foi criado uma tela para que o administrador adicione as vagas do seu estacionamento, bem como o valor da vaga e o local enumerado desta vaga. A partir desta adição que é realizado todo o processo do software administrador. Seu funcionamento é bem simples, consistindo de *inputs* e a partir dos valores enviados pelo administrador é realizado a ação de clicar no botão *OK* e o mesmo ativa o método *update_adicionar*.

```python
def tela_adicionar(self):
			adicionar_vagas = Tk()
			Label(adicionar_vagas, text='Valor vaga por hora', background='#B0AEAE', fg="black").grid(row=90)
			Label(adicionar_vagas, text='Local', background='#B0AEAE', fg="black").grid(row=100)

			self.valor_vaga=Entry(adicionar_vagas)
			self.valor_vaga.grid(row=90, column=10)

			self.local=Entry(adicionar_vagas)
			self.local.grid(row=100, column=10)

			Button(adicionar_vagas, text='OK', command=self.update_adicionar, background='#4E4E4E', fg="black").grid(row=100, column = 30, sticky=W, pady=4)
			adicionar_vagas.geometry('400x260')
			adicionar_vagas.configure(background='#B0AEAE')
```

A partir do click em *OK* por parte do administrador é criado um evento que realiza a inserção dos valores digitados e adicionado no banco de dados, mais precisamente na tabela *Vaga*, se a inserção for correta é enviado uma mensagem dizendo que teve êxito na inserção.

```python
		def update_adicionar(self):
			db = MySQLdb.connect(host="localhost",
                     user="root",
                     passwd="asafaster",
                     db="SistemaEstacionamento")
			cursor = db.cursor()
			valor_vaga1 = self.valor_vaga.get()
			local1 = self.local.get()
			cursor.execute("SELECT nomeVaga FROM Vaga where nomeVaga = %s",(local1, ))
			numlinhas = cursor.fetchall()
			if len(numlinhas) == 0:
				cursor.execute("INSERT INTO Vaga(nomeVaga, valorPorVaga, ocupada) values (%s,%s,%s)",(local1, valor_vaga1,0))
				db.commit()
				tkMessageBox.showinfo("Mensagem", "Vaga Adicionada com sucesso!")
			else:
				cursor.execute("UPDATE Vaga SET nomeVaga=%s, valorPorVaga=%s WHERE nomeVaga =%s",(local1, valor_vaga1, local1))
				db.commit()
				tkMessageBox.showinfo("Mensagem", "Vaga Atualizada com sucesso!")
			db.close()
```

Um dos métodos mais importantes de todo o projeto. Este método consiste em toda a estrutura lógica do sistema, seu objetivo é enviar os dados do microcontrolador para o banco de dados. Para uma melhor aprendizado dividiremos esse código em duas partes.

A primeira parte consiste de todo o código antes do *While True*. Essa primeira parte são as inicializações do método, como a criação da conexão com o banco de dados, declaração de variáveis que serão utilizados e também da conexão com o microcontrolador, essa conexão é feita pela biblioteca *Serial*.

A segunda parte consiste do *While True* onde dentro deste laço de repetição é realizada a coleta dos valores vindo do arduino. As primeiras modificações no banco de dados são feitos, onde quando o carro entrar na vaga de estacionamento, aplicamos o valor *1* para a coluna ocupada na tabela Vaga, o mesmo acontece em ambos os sensores (no caso 2 sensores). Após aplicar o valor 1 para a vaga que esteja sendo usada, realizamos uma lógica de inserção do horário da vaga juntamente com o identificador daquela vaga que está sendo usada, está lógica é igualmente aplicada para os dois sensores. 

```python
def leitura_arduino(self):
			db = MySQLdb.connect(host="localhost",
                     user="root",
                     passwd="asafaster",
                     db="SistemaEstacionamento")
			a2estaOcupada = 0
			a3estaOcupada = 0
			#Parte de Conexão arduino
			cursor = db.cursor()
			ser = serial.Serial('/dev/ttyUSB0', 9600)
			ser.write('5')
			cursor.execute("SELECT valorPorVaga from Vaga")
			valor_por_vaga = cursor.fetchall()
			valor_por_segundo = valor_por_vaga[0][0]/3600
			#ser.write(b'5') #Prefixo b necessario se estiver utilizando Python 3.X
			while True:
				valor1 = ser.readline()
				valor2 = ser.readline()
				sensor1 = valor1.split(":")
				sensor2 = valor2.split(":")
				print ("Local " +sensor1[0])
				print ("ocupada " +sensor1[1])
				print ("Local " +sensor2[0])
				print ("ocupada " +sensor2[1])
				try:	
					cursor.execute("UPDATE Vaga SET ocupada=%s WHERE nomeVaga =%s",(int(sensor1[1]), sensor1[0]))
					db.commit()
				except (AttributeError, MySQLdb.OperationalError):
					db.connect()
					cursor = db.cursor()
					cursor.execute("UPDATE Vaga SET ocupada=%s WHERE nomeVaga =%s",(int(sensor1[1]), sensor1[0]))
					db.commit()
				try:
					cursor.execute("UPDATE Vaga SET ocupada=%s WHERE nomeVaga =%s",(int(sensor2[1]), sensor2[0]))
					db.commit()
				except (AttributeError, MySQLdb.OperationalError):
					db.connect()
					cursor = db.cursor()
					cursor.execute("UPDATE Vaga SET ocupada=%s WHERE nomeVaga =%s",(int(sensor2[1]), sensor2[0]))
					db.commit()
				a2_ocupado = sensor1[1]
				a3_ocupado = sensor2[1]

				if("1" in a2_ocupado and a2estaOcupada == 0):
					horario_entrada = datetime.now()
					try:
						cursor.execute("INSERT INTO UsoVaga(horarioEntrada,Vaga_idVaga) VALUES (%s,2)",(horario_entrada, ))
						db.commit()
					except (AttributeError, MySQLdb.OperationalError):
						db.connect()
						cursor = db.cursor()
						cursor.execute("INSERT INTO UsoVaga(horarioEntrada,Vaga_idVaga) VALUES (%s,2)",(horario_entrada, ))
						db.commit()
					cursor.execute("SELECT max(idUsoVaga) from UsoVaga")
					resposta = cursor.fetchall()
					if(len(resposta)==0):
						resposta = 0
					else:
						resposta = int(resposta[0][0])
					self.controle_id = resposta
					print("controle "+ str(self.controle_id))
					a2estaOcupada = 1

				if("1" in a3_ocupado and a3estaOcupada == 0):
					horario_entrada = datetime.now()
					try:
						cursor.execute("INSERT INTO UsoVaga(horarioEntrada,Vaga_idVaga) VALUES (%s,3)",(horario_entrada, ))
						db.commit()
					except (AttributeError, MySQLdb.OperationalError):
						db.connect()
						cursor = db.cursor()
						cursor.execute("INSERT INTO UsoVaga(horarioEntrada,Vaga_idVaga) VALUES (%s,3)",(horario_entrada, ))
						db.commit()
					cursor.execute("SELECT max(idUsoVaga) from UsoVaga")
					resposta = cursor.fetchall()
					if(len(resposta)==0):
						resposta = 0
					else:
						resposta = int(resposta[0][0])
					self.controle_id_2 = resposta
					print("controle2: "+str(self.controle_id_2))
					a3estaOcupada = 1

				if("0" in a2_ocupado and a2estaOcupada == 1):
					horario_saida = datetime.now()
					try:
						cursor.execute("UPDATE UsoVaga SET horarioSaida=%s where idUsoVaga=%s",(horario_saida,str(self.controle_id)))
						db.commit()
					except (AttributeError, MySQLdb.OperationalError):
						db.connect()
						cursor = db.cursor()
						cursor.execute("UPDATE UsoVaga SET horarioSaida=%s where idUsoVaga=%s",(horario_saida,str(self.controle_id)))
						db.commit()
					a2estaOcupada = 0
						
				if("0" in a3_ocupado and a3estaOcupada == 1):
					horario_saida = datetime.now()
					try:
						cursor.execute("UPDATE UsoVaga SET horarioSaida=%s where idUsoVaga=%s",(horario_saida,str(self.controle_id_2)))
						db.commit()
					except (AttributeError, MySQLdb.OperationalError):
						db.connect()
						cursor = db.cursor()
						cursor.execute("UPDATE UsoVaga SET horarioSaida=%s where idUsoVaga=%s",(horario_saida,str(self.controle_id_2)))
						db.commit()
					a3estaOcupada = 0
``` 
**[Conhecendo a parte Cliente do Projeto](https://github.com/jfilhoGN/SistemaEstacionamento/wiki/Cliente)**
