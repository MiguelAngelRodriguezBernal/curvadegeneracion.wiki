# Documentación

## 1. Curvas de Generación de energía eléctrica en Colombia: 
El siguiente Jupyter Notebook describe el proceso de análisis de datos para la visualización de la curva de generación de una planta de generación fotovoltaica en Colombia. Por:
Miguel Ángel Rodríguez Bernal (https://www.linkedin.com/in/miguel-\%C3\%A1ngel-rodriguez-bernal-5196a36a/)
### 1.1 Ask/ Preguntas
El primer paso del análisis de datos es REALIZAR PREGUNTAS EFECTIVAS. Las preguntas son
las siguientes:
1. ¿Cómo se construye la curva de generación de una planta de generación fotovoltaica?
2. ¿Cuáles son las plantas de generación fotovoltaica actuales de Colombia?
### 1.2. Prepare/Preparación
La preparación de los datos es un paso fundamental, en esta fase se recolectan los datos directamente desde las fuentes de información necesarias para resolver las preguntas realizadas inicialmente. Para esto, se utilizará una fuente de información confiable, original, completa, actualizada
y citada. En este caso se utilizará la información pública del Administrador del Mercado de Energía Mayorista: XM.

#importación de librerías

`import requests`

#definición de funciones

`def descarga(link,file):

    resp = requests.get(link)

    output = open(file,'wb')

    output.write(resp.content)

    output.close()

    print("Archivo descargado:",file)`

#asignación de variables

    `link = "http://portalbissrs.xm.com.co/oferta/Histricos/Generacion_(kWh)_2021.xlsx"

    file = "COLOMBIA_Generacion_2021_kWh.xlsx"

    descarga(link,file)`

Esto descargara un archivo: COLOMBIA_Generacion_2021_kWh.xlsx, el cual contiene los datos históricos de generación de energía.

#lectura del archivo descargado

`import pandas as pd`

#conversión excel a csv

`read_file = pd.read_excel(r"COLOMBIA_Generacion_2021_kWh.xlsx",header = 2)`

`read_file.to_csv(r"COLOMBIA_Generacion_2021_kWh.csv", index = None, header=True)`

#gathering

`df = pd.read_csv("COLOMBIA_Generacion_2021_kWh.csv",sep = ',')`

`df`

El anterior código nos permite visualizar la tabla de plantas de generación por nombre tipo y capacidad instalada

### 1.3. Process/Procesar
En la fase de PROCESAR se realizará un filtrado, ordenamiento y limpieza de los datos obtenidos en la fase de PREPARAR

`df = df.fillna(0)` #reemplazamos datos na por 0

`df["Fecha"] = pd.to_datetime(df["Fecha"])` #cambiamos el tipo de dato de la columna fecha a datetype

`df = df[df['Tipo Generación'] == 'TERMICA']` #filtrado tipo recurso`

#df_fecha_escogida = df[df['Fecha'] == 'yyyy-mm-dd']

     fecha = '2021-06-07' #<-INGRESAR DATO MANUALMENTE

     df_fecha_escogida = df[df['Fecha'] == fecha]

     df_fecha_escogida

#escoger el recurso que se quiere analizar

     recurso = 'AUTOG REFICAR' _<---INGRESAR DATO MANUALMENTE_

     df_fechayrecurso_escogidos = df_fecha_escogida[df_fecha_escogida['Recurso'] == recurso]

     df_fechayrecurso_escogidos;

     df_analize = df_fechayrecurso_escogidos.T

     df_analize.columns = ['Valor']

     df_analize;

     df_analize_kWh = df_analize.iloc[9:-1]

     df_analize_kWh.columns = ['kWh']

     df_analize_kWh;

Para Graficar usaremos el siguiente codigo

    import matplotlib.pyplot as plt # library for visualization

    import seaborn as sns # library for visualization


#Visualización

    labels = ["Gen-kWh"]

    sns.set_style("whitegrid")

    titulo = 'Curva_generación_planta_fotovoltaica_COLOMBIA - ' + recurso + 'Fecha- ' + fecha

    plt.figure(figsize = (20,8))

    plt.plot(df_analize_kWh.index,



    df_analize_kWh["kWh"],

    color = "#FFCC00",

    linewidth=4.0)

    plt.title('Curva de generación planta Termica COLOMBIA - ' + recurso + 'Fecha: ' + fecha, fontsize = 14, fontweight = "bold")
   
    plt.ylabel("kWh")

    plt.legend(labels = labels, fontsize = "large")

    plt.savefig(titulo + '.svg', format='svg', dpi=1200)

    plt.show()

![50%](https://media-exp3.licdn.com/dms/image/C4D22AQEKfdS8yz0d-w/feedshare-shrink_1280/0/1623367684572?e=1626307200&v=beta&t=9GSpanzaxU5TjXycUJ1SLL35JltJZlCGqL9dfV83s1I)

