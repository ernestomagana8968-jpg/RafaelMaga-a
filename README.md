import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

# ==========================
# CARGAR BASE DE DATOS
# ==========================

archivo = 'datos_USA.xls'

# Leer archivo Excel
raw = pd.read_excel(archivo)

# ==========================
# LIMPIEZA DE DATOS
# ==========================

# Tomar desde la fila correcta
base = raw.iloc[3:].copy()

# Renombrar columnas
columnas = ['Country Name', 'Country Code', 'Indicator Name', 'Indicator Code']

anios = list(range(1960, 2026))
columnas.extend(anios)

base.columns = columnas

# ==========================
# SELECCIONAR VARIABLE
# ==========================

# Variable de ejemplo:
# Homicidios intencionales por cada 100,000 habitantes

filtro = base['Indicator Name'].str.contains('Homicidios', case=False, na=False)

serie = base[filtro].iloc[0, 4:]

# Convertir a numérico
serie = pd.to_numeric(serie, errors='coerce')

# Eliminar valores vacíos
serie = serie.dropna()

# ==========================
# DATOS NO AGRUPADOS
# ==========================

media = serie.mean()
mediana = serie.median()
moda = serie.mode()[0]

print('MEDIDAS DE TENDENCIA CENTRAL (NO AGRUPADOS)')
print(f'Media: {media}')
print(f'Mediana: {mediana}')
print(f'Moda: {moda}')

# ==========================
# GRAFICA HISTOGRAMA
# ==========================

plt.figure(figsize=(8,5))
plt.hist(serie, bins=8)
plt.title('Histograma de homicidios en USA')
plt.xlabel('Valor')
plt.ylabel('Frecuencia')
plt.grid(True)
plt.savefig('histograma_no_agrupados.png')
plt.close()

# ==========================
# DATOS AGRUPADOS
# ==========================

# Crear intervalos
intervalos = pd.cut(serie, bins=6)

# Tabla de frecuencias
frecuencias = intervalos.value_counts().sort_index()
# Marca de clase
marcas = [interval.mid for interval in frecuencias.index]

# Frecuencias
f = frecuencias.values

# Media agrupada
media_agrupada = np.sum(np.array(marcas) * f) / np.sum(f)

print('\nMEDIDAS DE TENDENCIA CENTRAL (AGRUPADOS)')
print(f'Media agrupada: {media_agrupada}')

# ==========================
# GRAFICA DATOS AGRUPADOS
# ==========================

plt.figure(figsize=(8,5))
frecuencias.plot(kind='bar')
plt.title('Frecuencias agrupadas')
plt.xlabel('Intervalos')
plt.ylabel('Frecuencia')
plt.xticks(rotation=45)
plt.tight_layout()
plt.savefig('grafica_agrupados.png')
plt.close()

# ==========================
# EXPORTAR RESULTADOS
# ==========================

with open('resultados.txt', 'w', encoding='utf-8') as archivo:
    archivo.write('MEDIDAS DE TENDENCIA CENTRAL\n\n')

    archivo.write('DATOS NO AGRUPADOS\n')
    archivo.write(f'Media: {media}\n')
    archivo.write(f'Mediana: {mediana}\n')
    archivo.write(f'Moda: {moda}\n\n')

    archivo.write('DATOS AGRUPADOS\n')
    archivo.write(f'Media agrupada: {media_agrupada}\n')

print('\nProceso terminado correctamente.')


import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

# ==========================
# CARGAR BASE DE DATOS
# ==========================

archivo = 'datos_USA.xls'

raw = pd.read_excel(archivo)

# ==========================
# LIMPIEZA
# ==========================

base = raw.iloc[3:].copy()

columnas = ['Country Name', 'Country Code',
             'Indicator Name', 'Indicator Code']

anios = list(range(1960, 2026))

columnas.extend(anios)

base.columns = columnas

# ==========================
# BUSCAR NATALIDAD MASCULINA
# ==========================

filtro = base['Indicator Name'].str.contains(
    'male birth|natalidad masculina|male',
    case=False,
    na=False
)

print(base[filtro]['Indicator Name'])

# Seleccionar primera coincidencia
serie = base[filtro].iloc[0]

# Extraer datos 2015-2020
datos = serie[[2015, 2016, 2017, 2018, 2019, 2020]]

# Convertir a numérico
datos = pd.to_numeric(datos, errors='coerce')

# Eliminar vacíos
datos = datos.dropna()

print("\nDATOS 2015-2020")
print(datos)

# ==========================
# MEDIDAS DE DISPERSIÓN
# ==========================

# Rango
rango = datos.max() - datos.min()

# Cuartiles
Q1 = datos.quantile(0.25)
Q3 = datos.quantile(0.75)

# Rango intercuartílico
RIC = Q3 - Q1

# Varianza
varianza = np.var(datos, ddof=1)

# Desviación estándar
desviacion_estandar = np.std(datos, ddof=1)

# Media
media = np.mean(datos)

# Desviación media
desviacion_media = np.mean(np.abs(datos - media))

# ==========================
# RESULTADOS
# ==========================

print("\nMEDIDAS DE DISPERSIÓN")

print(f"Rango: {rango}")

print(f"Q1: {Q1}")
print(f"Q3: {Q3}")

print(f"Rango Intercuartílico: {RIC}")

print(f"Varianza: {varianza}")

print(f"Desviación estándar: {desviacion_estandar}")

print(f"Desviación media: {desviacion_media}")

# ==========================
# GRÁFICA DE LÍNEA
# ==========================

plt.figure(figsize=(8,5))

plt.plot(datos.index, datos.values, marker='o')

plt.title('Natalidad masculina 2015-2020')

plt.xlabel('Año')

plt.ylabel('Natalidad')

plt.grid(True)

plt.savefig('natalidad_masculina.png')

plt.close()

# ==========================
# BOXPLOT
# ==========================

plt.figure(figsize=(6,5))

plt.boxplot(datos)

plt.title('Boxplot natalidad masculina')

plt.ylabel('Valores')

plt.savefig('boxplot_natalidad.png')

plt.close()

# ==========================
# EXPORTAR RESULTADOS
# ==========================

with open('dispersion_resultados.txt', 'w', encoding='utf-8') as archivo:

    archivo.write('MEDIDAS DE DISPERSIÓN\n\n')

    archivo.write(f'Rango: {rango}\n')

    archivo.write(f'Q1: {Q1}\n')
    archivo.write(f'Q3: {Q3}\n')

    archivo.write(f'Rango Intercuartílico: {RIC}\n')

    archivo.write(f'Varianza: {varianza}\n')

    archivo.write(f'Desviación estándar: {desviacion_estandar}\n')

    archivo.write(f'Desviación media: {desviacion_media}\n')

print("\nProceso terminado correctamente.")

from matplotlib_venn import venn2
import matplotlib.pyplot as plt
import pandas as pd

# ==========================
# VARIABLE MASCULINA
# ==========================

filtro = base['Indicator Name'].str.contains(
    'Intentional homicides, male',
    case=False,
    na=False
)

print(base[filtro]['Indicator Name'])

# Seleccionar fila
serie = base[filtro].iloc[0]

# ==========================
# DATOS 1990-2010
# ==========================

datos = serie[list(range(1990, 2011))]

datos = pd.to_numeric(datos, errors='coerce')

datos = datos.dropna()

print("\nDatos encontrados:")
print(datos)

# ==========================
# CREAR CONJUNTOS
# ==========================

# Grupo A: 1990-2000
grupo_A = set(range(1990, 2001))

# Grupo B: 2000-2010
grupo_B = set(range(2000, 2011))

# ==========================
# DIAGRAMA DE VENN
# ==========================

plt.figure(figsize=(7,7))

venn2(
    [grupo_A, grupo_B],
    set_labels=('1990-2000', '2000-2010')
)

plt.title('Homicidios masculinos 1990-2010')

plt.savefig('venn_homicidios_masculinos.png')

plt.close()

print("\nDiagrama de Venn generado correctamente.")


from scipy.stats import binom
from scipy.stats import poisson
from scipy.stats import hypergeom
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

# ==================================================
# DISTRIBUCIÓN BINOMIAL
# ==================================================

# Buscar emisiones CO2

filtro_co2 = base['Indicator Name'].str.contains(
    'CO2 emissions',
    case=False,
    na=False
)

print(base[filtro_co2]['Indicator Name'])

serie_co2 = base[filtro_co2].iloc[0]

datos_co2 = serie_co2[list(range(2000, 2006))]

datos_co2 = pd.to_numeric(datos_co2, errors='coerce')

datos_co2 = datos_co2.dropna()

print("\nDatos CO2:")
print(datos_co2)

# Contar reducciones

reducciones = 0

for i in range(1, len(datos_co2)):
    if datos_co2.iloc[i] < datos_co2.iloc[i - 1]:
        reducciones += 1

# Parámetros binomiales

n = 6
x = 3
p = reducciones / (len(datos_co2)-1)

# Probabilidad binomial

prob_binomial = binom.pmf(x, n, p)

print("\nDISTRIBUCIÓN BINOMIAL")
print(f"Probabilidad: {prob_binomial}")

# ==================================================
# DISTRIBUCIÓN POISSON
# ==================================================

# λ = 5
lamda = 5

# Exactamente 1 homicidio
x_poisson = 1

prob_poisson = poisson.pmf(x_poisson, lamda)

print("\nDISTRIBUCIÓN POISSON")
print(f"Probabilidad: {prob_poisson}")

# ==================================================
# DISTRIBUCIÓN HIPERGEOMÉTRICA
# ==================================================

# Usaremos homicidios masculinos como variable masculina real

filtro_natalidad = base['Indicator Name'].str.contains(
    'Intentional homicides, male',
    case=False,
    na=False
)

serie_natalidad = base[filtro_natalidad].iloc[0]

datos_natalidad = serie_natalidad[list(range(2000, 2011))]

datos_natalidad = pd.to_numeric(datos_natalidad, errors='coerce')

datos_natalidad = datos_natalidad.dropna()

print("\nDatos masculinos:")
print(datos_natalidad)

# Contar crecimientos

crecimientos = 0

for i in range(1, len(datos_natalidad)):
    if datos_natalidad.iloc[i] > datos_natalidad.iloc[i - 1]:
        crecimientos += 1

# Parámetros hipergeométricos

N = len(datos_natalidad)
K = crecimientos
n_hiper = 3
x_hiper = 3

prob_hiper = hypergeom.pmf(x_hiper, N, K, n_hiper)

print("\nDISTRIBUCIÓN HIPERGEOMÉTRICA")
print(f"Probabilidad: {prob_hiper}")

# ==================================================
# GRÁFICA BINOMIAL
# ==================================================

x_vals = np.arange(0, n+1)

y_vals = binom.pmf(x_vals, n, p)

plt.figure(figsize=(8,5))

plt.bar(x_vals, y_vals)

plt.title('Distribución Binomial')

plt.xlabel('Número de reducciones')

plt.ylabel('Probabilidad')

plt.savefig('binomial.png')

plt.close()

# ==================================================
# GRÁFICA POISSON
# ==================================================

x_vals_poisson = np.arange(0, 15)

y_vals_poisson = poisson.pmf(x_vals_poisson, lamda)

plt.figure(figsize=(8,5))

plt.bar(x_vals_poisson, y_vals_poisson)

plt.title('Distribución Poisson')

plt.xlabel('Número de homicidios')

plt.ylabel('Probabilidad')

plt.savefig('poisson.png')

plt.close()

# ==================================================
# GRÁFICA HIPERGEOMÉTRICA
# ==================================================

x_vals_hiper = np.arange(0, n_hiper+1)

y_vals_hiper = hypergeom.pmf(x_vals_hiper, N, K, n_hiper)

plt.figure(figsize=(8,5))

plt.bar(x_vals_hiper, y_vals_hiper)

plt.title('Distribución Hipergeométrica')

plt.xlabel('Crecimientos')

plt.ylabel('Probabilidad')

plt.savefig('hipergeometrica.png')

plt.close()

print("\nProceso terminado correctamente.")

from scipy.stats import norm
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

# ==================================================
# DISTRIBUCIÓN ESTÁNDAR
# ==================================================

# Buscar exportaciones tecnológicas

filtro_export = base['Indicator Name'].str.contains(
    'Medium and high-tech exports',
    case=False,
    na=False
)

print(base[filtro_export]['Indicator Name'])

# Seleccionar fila
serie_export = base[filtro_export].iloc[0]

# Tomar todos los años
datos_export = serie_export[4:]

# Convertir a numérico
datos_export = pd.to_numeric(datos_export, errors='coerce')

# Eliminar vacíos
datos_export = datos_export.dropna()

print("\nDatos exportaciones:")
print(datos_export)

# Media
media = np.mean(datos_export)

# Desviación estándar
desviacion = np.std(datos_export)

print(f"\nMedia: {media}")
print(f"Desviación estándar: {desviacion}")

# Probabilidad entre 15 y 25

prob_15_25 = norm.cdf(25, media, desviacion) - norm.cdf(15, media, desviacion)

print("\nDISTRIBUCIÓN ESTÁNDAR")
print(f"Probabilidad entre 15% y 25%: {prob_15_25}")

# ==================================================
# DISTRIBUCIÓN NORMAL ESTÁNDAR
# ==================================================

# Valores Z dados

z_homicidios = 1.85
z_tierras = -1.15

# Comparar alejamientos

abs_homicidios = abs(z_homicidios)
abs_tierras = abs(z_tierras)

print("\nDISTRIBUCIÓN NORMAL ESTÁNDAR")

if abs_homicidios > abs_tierras:
    print("La tasa de homicidios se alejó más del promedio histórico.")
    print("Dirección: por encima del promedio.")
else:
    print("Las tierras cultivables se alejaron más del promedio histórico.")
    print("Dirección: por debajo del promedio.")

# ==================================================
# GRÁFICA DISTRIBUCIÓN NORMAL
# ==================================================

x = np.linspace(media - 4*desviacion,
                media + 4*desviacion,
                1000)

y = norm.pdf(x, media, desviacion)

plt.figure(figsize=(8,5))

plt.plot(x, y)

# Área entre 15 y 25
x_fill = np.linspace(15, 25, 100)

y_fill = norm.pdf(x_fill, media, desviacion)

plt.fill_between(x_fill, y_fill, alpha=0.5)

plt.title('Distribución Normal')

plt.xlabel('Exportaciones de alta tecnología')

plt.ylabel('Densidad')

plt.grid(True)

plt.savefig('distribucion_normal.png')

plt.close()

# ==================================================
# GRÁFICA Z SCORES
# ==================================================

categorias = ['Homicidios', 'Tierras cultivables']

valores = [z_homicidios, z_tierras]

plt.figure(figsize=(7,5))

plt.bar(categorias, valores)

plt.title('Comparación de valores Z')

plt.ylabel('Valor Z')

plt.grid(True)

plt.savefig('z_scores.png')

plt.close()

print("\nProceso terminado correctamente.")

import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

# ==================================================
# ÍNDICE DE PAASCHE
# ==================================================

# Usaremos:
# Price level index (Households and NPISHs Final consumption expenditure...)

filtro_dolar = base['Indicator Name'].str.contains(
    'Price level index',
    case=False,
    na=False
)

print(base[filtro_dolar]['Indicator Name'])

serie_dolar = base[filtro_dolar].iloc[0]

# Datos 2019 y 2020

precio_2019 = pd.to_numeric(serie_dolar[2019], errors='coerce')

precio_2020 = pd.to_numeric(serie_dolar[2020], errors='coerce')

print("\nÍndice de precios:")
print(f"2019: {precio_2019}")
print(f"2020: {precio_2020}")

# Índice Paasche

indice_paasche = (precio_2020 / precio_2019) * 100

print("\nÍNDICE DE PAASCHE")
print(f"Índice: {indice_paasche}")

# ==================================================
# ÍNDICE DE LASPEYRES
# ==================================================

# Variable real encontrada

filtro_gasto = base['Indicator Name'].str.contains(
    'Households and NPISHs Final consumption expend',
    case=False,
    na=False
)

print(base[filtro_gasto]['Indicator Name'])

serie_gasto = base[filtro_gasto].iloc[0]

gasto_2019 = pd.to_numeric(serie_gasto[2019], errors='coerce')

gasto_2020 = pd.to_numeric(serie_gasto[2020], errors='coerce')

print("\nGasto hogares:")
print(f"2019: {gasto_2019}")
print(f"2020: {gasto_2020}")

# Índice Laspeyres

indice_laspeyres = (gasto_2020 / gasto_2019) * 100

print("\nÍNDICE DE LASPEYRES")
print(f"Índice: {indice_laspeyres}")

# ==================================================
# ÍNDICE DE FISHER
# ==================================================

indice_fisher = np.sqrt(indice_paasche * indice_laspeyres)

print("\nÍNDICE DE FISHER")
print(f"Índice: {indice_fisher}")

# ==================================================
# GRÁFICA
# ==================================================

indices = ['Paasche',
            'Laspeyres',
            'Fisher']

valores = [indice_paasche,
            indice_laspeyres,
            indice_fisher]

plt.figure(figsize=(8,5))

plt.bar(indices, valores)

plt.title('Índices de medición')

plt.ylabel('Valor')

plt.grid(True)

plt.savefig('indices_medicion.png')

plt.close()

print("\nProceso terminado correctamente.")
