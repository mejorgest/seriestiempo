# seriestiempo

import pandas as pd
from random import sample
from datetime import date
from datetime import datetime
import locale
import matplotlib.pyplot as plt
import plotly.graph_objects as go
#Objetos tipo date y datetime
#Cuando trabajemos con fechas debemos asegurarnos que nuestras fechas estén en tipo date o tipo datetime.

#date: Utilizaremos el tipo date cuando trabajemos fechas sin horas, es decir, solo presentan el año, mes y día.

#datetime: Utilizaremos el tipo datetime cuando trabajemos fechas con horas.

from datetime import date
from datetime import datetime

#Para convertir texto a tipo fecha utilizaremos la función strptime la cual debe recibir el texto y el formato en #el que se encuentra dicho texto para obtener los elementos de la fecha correctamente. Para expresar los #múltiples formatos que podemos encontrar se ha definido una nomenclatura estándar que podemos ver en la siguiente tabla:



#NOTA: Para trabajar con fechas en español se debe correr la siguiente instrucción, ya que por defecto la #función espera los nombres en inglés.

# MAC
import locale
locale.setlocale(locale.LC_TIME, "es_ES")
# WINDOWS
import locale
locale.setlocale(locale.LC_ALL, "es_ES")
# LINUX
import locale
locale.setlocale(locale.LC_ALL, ('es_ES', 'UTF-8'))

#Como se menciono anteriormente para convertir a tipo date y datetime debemos utilizar la funcion strptime. Por #ejemplo:
fecha = "2021-07-25"
datetime.strptime(fecha, '%Y-%m-%d').date() # Para obtener fechas de tipo date debemos realizar la conversión con el comando .date() al final.
datetime.date(2021, 7, 25)
fecha = "25 de julio del 2021"
datetime.strptime(fecha, '%d de %B del %Y').date()
datetime.date(2021, 7, 25)
fecha = "Hoy es jueves 25 de julio, 2021"
datetime.strptime(fecha, 'Hoy es %A %d de %B, %Y').date()
datetime.date(2021, 7, 25)
#Manejo de Fechas
#Ya que las fechas son de suma importancia para una serie de tiempo es importante manejarlas ya que en #ocasiones va a ser necesario corregirlas, por tanto python nos permite:

#Crear fechas a partir de texto.

#Extraer y modificar componentes de una fecha (segundos, minutos, horas, día, semana, mes, año).

#Realizar operaciones aritméticas con fechas (sumas, diferencias, intervalos, redondeo).


Una vez tenemos nuestros datos en formato fecha, es posible extraer los componentes de una fecha:

fecha = datetime(2021, 7, 25, 8, 32, 7)
#Día
fecha.day
25
#Mes
fecha.month
7
#Año
fecha.year
2021
#Horas
fecha.hour
8
#Minutos
fecha.minute
32
#Segundos
fecha.second
7
#Número del día de la semana (0 = lunes | 6 = Domigo)
datetime.weekday(fecha)
6
#Nombre del día de la semana (abreviatura)
fecha.strftime('%a')
'dom'
#Nombre del día de la semana (completo)
fecha.strftime('%A')
'domingo'


#Cuando realizamos una “suma” entre fechas lo que estamos haciendo es incrementar el valor de la fecha en #alguno de sus componentes, por ejemplo, si sumamos a una fecha 1 día, tendremos como resultado la fecha #original pero el valor del día incrementara en 1. Es necesario cargar la función timedelta del paquete #datetime:

from datetime import timedelta
fecha = datetime(2021, 7, 25, 8, 32, 7)
#Agregar días
fecha + timedelta(days = 1) # Obtenemos la fecha de 1 día después.
datetime.datetime(2021, 7, 26, 8, 32, 7)
fecha - timedelta(days = 1) # Obtenemos la fecha de 1 día anterior.
datetime.datetime(2021, 7, 24, 8, 32, 7)
fecha + timedelta(days = 10) # Obtenemos la fecha de 10 días después.
datetime.datetime(2021, 8, 4, 8, 32, 7)
#Agregar semanas
fecha + timedelta(weeks = 1) # Obtenemos la fecha de 1 semana después.
datetime.datetime(2021, 8, 1, 8, 32, 7)
fecha - timedelta(weeks = 1) # Obtenemos la fecha de 1 semana anterior.
datetime.datetime(2021, 7, 18, 8, 32, 7)
fecha + timedelta(weeks = 10) # Obtenemos la fecha de 10 semanas después.
datetime.datetime(2021, 10, 3, 8, 32, 7)
#Agregar Horas
fecha + timedelta(hours = 1) # Obtenemos la fecha de 1 hora después.
datetime.datetime(2021, 7, 25, 9, 32, 7)
fecha - timedelta(hours = 1) # Obtenemos la fecha de 1 hora antes.
datetime.datetime(2021, 7, 25, 7, 32, 7)
fecha + timedelta(hours = 24) # Obtenemos la fecha de 24 horas después.
datetime.datetime(2021, 7, 26, 8, 32, 7)

#Corrección de Fechas
#Generalmente vamos a encontrar datos con fechas faltantes (es decir, fechas en las que que no se cuenta con #el dato en estudio), esto puede ser debido a días feriados (por lo cual no se recolectaron datos dicho día), #error humano, etc. En estos casos nos vemos obligados a corregir la tabla de datos realizando una imputación #de datos en las fechas que las que por alguna razón no se tiene en dato. A continuación se muestra un ejemplo #de los pasos a seguir para corregir corregir fechas y datos en esas fechas:

#Para ejemplificar cada uno de los siguientes pasos, vamos a crear una tabla de datos diaria con un año de #+historia. Y le quitaremos algunas fechas y sus datos al azar.
#Corrección de Fechas
#Generalmente vamos a encontrar datos con fechas faltantes (es decir, fechas en las que que no se cuenta con el #dato en estudio), esto puede ser debido a días feriados (por lo cual no se recolectaron datos dicho día), #error humano, etc. En estos casos nos vemos obligados a corregir la tabla de datos realizando una imputación #de datos en las fechas que las que por alguna razón no se tiene en dato. A continuación se muestra un ejemplo #de los pasos a seguir para corregir corregir fechas y datos en esas fechas:

fechas = pd.date_range(start = "2022-09-01 00:00:00", end = "2022-09-07 23:00:00", freq = 'h').tolist() # Creamos la primera semana de Septiembre
ventas = sample(range(1000), 168) # Creamos 168 valores al azar.
datos  = pd.DataFrame({'fecha': fechas, 'ventas': ventas}) # Creamos la tabla de datos.

datos  = datos.drop(sample(range(1, 167), 30), axis = 0) # Quitamos 30 filas al azar.

datos

#Obtenemos la fecha inicial y final de nuestros datos.
fecha_inicio = datos.fecha.to_list()[0]
fecha_final  = datos.fecha.to_list()[len(datos.fecha.to_list()) - 1]# Recuerde que en python se empieza en 0, por esto restamos 1
#Creamos todas las fechas desde la fecha inicial hasta la fecha final y comparamos con las fechas originales. #Si al comparar tenemos una lista vacia significa que no tenemos fechas faltantes, por lo cual ya no serían #necesarios los pasos posteriores.
total_fechas = pd.date_range(start = fecha_inicio, end = fecha_final, freq = 'h').tolist()
faltan_fechas = [x for x in total_fechas if x not in datos.fecha.to_list()]

# Una forma más sencilla de entender lo que hacer este for es verlo de la siguiente manera:
#faltan_fechas = []
#for x in total_fechas:
#    if x not in datos.fecha.to_list():
#        faltan_fechas.append(x)

faltan_fechas


#Con la función concat del paquete pandas uniremos las fechas faltantes y luego ordenamos los datos, observe #que el valor de los datos faltantes es un NaN.
datos = pd.concat([datos, pd.DataFrame({'fecha': faltan_fechas})], ignore_index = True) 
# Se añaden las fechas faltantes al final 
datos

datos = datos.sort_values(by = ['fecha']) # Se ordenan por fecha

datos

#En el paso anterior se agregaron las fechas con NaN en el resto de columnas, por tanto, como último paso #vamos a imputar datos en estas fechas. En este caso vamos a imputar usando la media aritmética. Se debe tener #en cuenta que en series de tiempo esto no es recomendable imputar con la media, es mucho mejor imputar #realizando un suavizado, esto se estará estudiando la próxima lección.

datos = datos.fillna(datos.ventas.mean(skipna = True))
datos


#Eliminar fechas
#En algunos casos muy específicos vamos a ocupar eliminar fechas para que la serie de tiempo sea equidistante. #Por ejemplo los fines de semana en caso de querer trabajar solo con días laborales.

fechas = pd.date_range(start = "2022-01-01", end = "2022-12-31", freq = 'D').tolist() # Creamos todo el año del 2022.
ventas = sample(range(1000), 365) # Creamos 366 valores al azar.
datos  = pd.DataFrame({'fecha': fechas, 'ventas': ventas})

datos

Eliminación de días de la semana.

# .dt.dayofweek extrae el día de la semana de cada fecha:0=lunes, 1=martes, …, 5=sábado, 6=domingo
datos[~datos.fecha.dt.dayofweek.isin([5, 6])]


#Series de tiempo (Pandas)
#l paquete pandas cuenta con un tipo de tabla denominado Series el cual se utiliza para trabajar con series de #tiempo. Este debe recibir los datos y el índice en el cual se indica las fechas con su respectiva frecuencia. #Aunque, este úlitmo parámetro es opcional lo mejor es siempre definirlo ya que para realizar modelos de #predicción es muy importante contar con las fechas y la frecuencia. Por tanto, tomar en cuenta la siguiente #tabla para definir la frecuencia:


#Primeramente debemos definir las fechas e indicar su frecuencia:

fechas = pd.DatetimeIndex(['2021-01-01', '2021-01-02', '2021-01-03'], freq = 'D')
fechas
DatetimeIndex(['2021-01-01', '2021-01-02', '2021-01-03'], dtype='datetime64[ns]', freq='D')
#Luego procedemos a crear la serie de tiempo:

ts = pd.Series([20, 50, 35], index = fechas)
ts
2021-01-01    20
2021-01-02    50
2021-01-03    35
Freq: D, dtype: int64
#También podemos definir la serie de tiempo a partir de un data.frame, por ejemplo con la tabla de datos que #se creo en el punto anterior:

datos


fechas = pd.DatetimeIndex(datos.fecha, freq = 'D')
ts = pd.Series(datos.ventas.values, index = fechas)
ts

Graficar una serie de tiempo
Para graficar una serie de tiempo debemos primeramente haber convertido los datos a un objeto Pandas Series. Para graficar una serie de tiempo podemos utilizar las siguientes funciones:

fechas = pd.date_range(start = "2021-01-01", end = "2022-12-31", freq = 'D') # Creamos los años 2021 y 2022.
ventas = sample(range(1000), 730) # Creamos 730 valores al azar.

ts = pd.Series(ventas, index = fechas)
ts


#Podemos graficar simplemente invocando la función plot de nuestro objeto.

import matplotlib.pyplot as plt
ts.plot()
plt.show()
#También podemos pasarle a la función plot del paquete matplotlib la serie de tiempo. A diferencia del caso #anterior de esta forma no se toma en cuenta la frecuencia por lo que el eje x puede variar un poco.

plt.plot(ts)
plt.show()

#El archivo “beer.csv” tiene las ventas mensuales de la producción de cerveza en Australia desde enero de 1956 #hasta agosto de 1995. En este archivo el vector está guardado como una columna, si fuera como una fila se le #debe transponer el vector para poder usarlo.

beer = pd.read_csv("../../../datos/beer.csv", delimiter = ';', decimal = ",", header = 0)
beer
fechas = pd.date_range(start = "1956-01-01", end = "1995-08-01", freq = 'MS')
ts = pd.Series(beer.beer.values, index = fechas)
ts

#Gráfico Básico plot
ts.plot()
plt.show()

ts_df = ts.to_frame(name = "beer")

fig = go.Figure()
no_plot = fig.add_trace(
  go.Scatter(x = ts_df.index.tolist(), y = ts_df.beer.tolist(), 
             mode = 'lines+markers')
)
no_plot = fig.update_xaxes(rangeslider_visible=True)
fig.show()



#Para ejemplificar cada uno de los siguientes pasos, vamos a crear una tabla de datos diaria con un año de #historia. Y le quitaremos algunas fechas y sus datos al azar.
