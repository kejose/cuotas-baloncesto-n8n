# Cuotas de baloncesto a Telegram (n8n)

Flujo de n8n que cada día a las 09:30 (Europe/Madrid) revisa el baloncesto de las próximas 24 horas y envía a
Telegram las favoritas con cuota entre 1,10 y 1,35, con la cuota mínima a partir de la cual compensa cada una.
Solo avisa: no apuesta.

## Qué necesitas

- n8n.
- Un bot de Telegram, creado con [@BotFather](https://t.me/BotFather), y tu `chat_id`.
- Una clave gratuita de [The Odds API](https://the-odds-api.com).
- Una clave gratuita de [API-Sports](https://api-sports.io), para la ACB y la Liga Femenina.

## Instalación

1. Crea un flujo vacío en n8n e importa `flujo-n8n.json` (*Import from file*).
2. Abre el nodo **Configuración** y rellena:

   | Campo | Valor |
   |---|---|
   | `token_telegram` | token del bot, sin la palabra `bot` delante |
   | `chat_id` | chat que recibe los avisos |
   | `clave_odds_api` | clave de The Odds API |
   | `clave_api_sports` | clave de API-Sports |

3. Pulsa *Execute workflow*. Si llega el mensaje, activa el flujo.

**No subas a GitHub el flujo exportado desde n8n una vez rellenado: llevaría tus claves.**

## Cómo decide

- Compara la probabilidad media del mercado con la de un modelo que usa los resultados de la temporada actual.
- La cuota mínima es 1 dividido entre la más baja de las dos probabilidades.
- Con modelo: NBA, WNBA, NCAA masculina y femenina, Euroliga, ACB y Liga Femenina. La NBL usa solo el mercado.
- Guarda sus pronósticos y comprueba después quién ganó. El registro solo funciona con el flujo activado.

## Ajustes

En **Configuración**: `cuota_min`, `cuota_max`, `max_avisos` y `mis_casas` (nombre de tu casa de apuestas en el aviso).

## Fuentes de resultados

[sportsdataverse-data](https://github.com/sportsdataverse/sportsdataverse-data), la API pública de la Euroliga y las
tablas de resultados de Wikipedia en inglés.

## Límites

- El modelo no conoce lesiones ni rotaciones, y no se ha demostrado que sea rentable.
- Los planes gratuitos limitan las consultas: 500 créditos al mes en The Odds API y 100 al día en API-Sports.
- Apostar puede hacerte perder dinero. Solo para mayores de 18 años.
