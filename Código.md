El código se compone de 2 archivos:
* CreacionDeArchivos
* implementacionCreacion

El código de CreacionDeArchivos fue generado automáticamente utilizando Python User Interface Compiler, que convierte un archivo .ui a un archivo .py.
El código de implementacionCreacion enlaza los elementos gráficos con acciones mediante funciones. Este se describe a continuación.

Las primeras líneas importan las distintas librerías necesarias para el funcionamiento de PyQt5. Además, se importa el archivo CreadorDeArchivos.
```py
import os
from PyQt5 import QtGui, QtCore
#from PyQt5.QtCore import *
#from PyQt5.QtGui import *
from CreadorDeArchivos import *
```
Posteriormente se crea una clase que contiene la ventana que se genera para la interfaz, y se define una función que inicializa la ventana con sus características. Dentro de esta función se definen las funciones que se deben ejecutar cuando se interactúa con la ventana. En este caso solo hay una función que se inicia cuando se presiona el botón.
```py
class Ui_CreadorArchivos(QtWidgets.QMainWindow,Ui_CreadorArchivos):
    def __init__(self, *args, **kwargs):
        QtWidgets.QMainWindow.__init__(self, *args, **kwargs)
        self.setupUi(self)
        #-------------------------
        #-------------------------
        self.pushButton.clicked.connect(self.apply)
```
Después se definen las distintas funciones que se realizan. Se separaron distintos pasos de la ejecución en diferentes funciones que se llaman dentro de otras para mantener un orden.

La función apply lee el contenido ingresado por el usuario y llama a la función create con los parámetros leídos.
```py 
    def apply(self):
        name = self.lineEdit.text()
        text = self.lineEdit_2.text()
        number = self.spinBox.value()
        self.create(name, text, number)
```
La función create crea el archivo con las características especificadas. La dirección de guardado debe modificarse en cada dispositivo. Utilizando un ciclo for, el archivo se escribe.
```py 
    def create(self, name, text, number):
        address = "/home/oskar/Downloads/" + name + ".txt"
        f = open(address,'w')
        for i in range(0,number):
            f.write(text + "\n")
        f.close()
        self.analize(address)
```
La función analize abre de nuevo el documento y busca las vocales y consonantes en cada línea.
```py 
    def analize(self, address):
        f = open(address,'r')
        x = ["a","e", "i", "o", "u"]
        vowels = 0
        consonants = 0
        while(True):
            line = f.readline()
            if line == "":
                break
            for j in line:
                if j in x:
                    vowels += 1
                elif j != "\n":
                    consonants += 1
        f.close()
        self.update(vowels, consonants)
```
 
Una vez que se lee todo el archivo, se actualizan las casillas en la ventana con los valores correspondientes en la función update.
```py
    def update(self, vowels, consonants):
        self.textBrowser.setText(str(vowels))
        self.textBrowser_2.setText(str(consonants))
```
