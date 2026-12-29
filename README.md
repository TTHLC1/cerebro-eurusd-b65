# Cerebro EURUSD B65 · bot gratuito para MetaTrader 4 y 5

Bot del canal de YouTube **Cerebro Estadístico**. Opera **EURUSD** con velas de **15 minutos**, take profit de **100 pips** y stop loss de **50 pips**. Antes de cada entrada, un **cerebro estadístico** estima la probabilidad de que la operación acabe en stop loss y decide si entra o no. En el panel del gráfico te explica por qué.

## ⬇️ Descarga

### [Descargar Cerebro-EURUSD-B65.zip](https://github.com/TTHLC1/cerebro-eurusd-b65/releases/latest/download/Cerebro-EURUSD-B65.zip)

Gratis y sin registro. Dentro del zip:

| Carpeta / archivo | Qué es |
|---|---|
| `MT4/MQL4/...` | El bot para MetaTrader 4 (`.ex4`) y los archivos del cerebro |
| `MT5/MQL5/...` | El bot para MetaTrader 5 (`.ex5`) y los archivos del cerebro |
| `Guia ... MT4.pdf` / `Guia ... MT5.pdf` | Instalación, configuración y cómo leer el panel |

## Instalación rápida (MT4; en MT5 es igual con la carpeta MQL5)

1. En MetaTrader: **Archivo > Abrir carpeta de datos**.
2. Copia ahí la carpeta **MQL4** del zip (acepta combinar carpetas).
3. Reinicia MetaTrader. El bot sale en el **Navegador > Asesores expertos**.
4. Arrástralo a un gráfico de **EURUSD**, marca **Permitir trading en vivo** (en MT5, **Permitir Algo Trading**) y activa el botón de trading automático.
5. Si el panel avisa de que falta historial, abre los gráficos que te dice y pulsa la tecla **Inicio** (Home) varias veces.

Todo lo demás (configuración, modo demo, cómo leer el panel) está en la guía PDF.

## Configuración

Solo tiene 5 ajustes: **riesgo por operación (%)**, **lote fijo**, **modo demo** (funciona igual pero sin abrir órdenes), **mostrar panel** y **número mágico**. El sufijo de los pares y la hora del servidor se detectan solos.

**Caducidad:** esta versión funciona hasta el **31/12/2027**. Desde 30 días antes el panel te avisa, y a partir de esa fecha deja de abrir operaciones nuevas (las que tenga abiertas las sigue hasta su TP o SL). La versión nueva estará en el canal.

## El backtest

Desde octubre de 2010, cuando el cerebro empieza a decidir, con un 1 % de riesgo por operación y costes incluidos:

| | Operaciones | Resultado | Peor caída |
|---|---|---|---|
| Sin cerebro (todas las señales) | 2.344 | −54,4 % | −88,3 % |
| **Con cerebro (las que acepta)** | **736** | **+142,7 %** | **−25,6 %** |
| Las que no acepta | 1.608 | −197,1 % | −218,1 % |

Todas las operaciones, una a una, están en el vídeo del backtest del canal.

## ⚠️ Aviso de riesgo

Material **educativo**. No es asesoramiento financiero ni una promesa de resultados. Operar con divisas y apalancamiento puede hacerte perder todo el dinero de la cuenta. Un backtest es el pasado: **pruébalo primero en una cuenta demo** y nunca arriesgues dinero que no puedas permitirte perder.
