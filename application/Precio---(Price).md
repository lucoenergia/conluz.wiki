--- English below ---

En el marco de las comunidades energéticas, entender el precio de la energía es esencial para una gestión eficiente de los recursos y la autosuficiencia económica. La venta de excedentes energéticos permite a las comunidades autofinanciarse, liberándolas de depender exclusivamente de subsidios externos. Además, esta venta genera ingresos que pueden reinvertirse en mejorar la infraestructura energética local y en otros proyectos para el desarrollo comunitario.

Conluz permite conocer diariamente los precios de la energía consulando los datos que ofrece OMIE.

# OMIE
OMIE es el operador de mercado eléctrico designado (NEMO, según la terminología europea) para la gestión del mercado diario e intradiario de electricidad en la Península Ibérica.

## Sincronización de datos
Conluz sincroniza con OMIE diariamente para obtener los precio de la energía de forma horaria. Para ello la aplicación dispone de una tarea programada (`org.lucoenergia.conluz.infrastructure.price.sync.SyncDailyPricesJob`) que cada día a las 6:00 AM hace una llamada a [www.omie.es](https://www.omie.es/) para descargar los precios horarios de ese día, los almacena en la base de datos Influx para que puedan ser consultados posteriormente a través de la API.

![OMIE prices sync sequence drawio](https://github.com/lucoenergia/conluz/assets/4686378/e9447802-53c4-4860-bd11-606aab0efdb9)

Los precios podrán ser posteriormente consultados a través del endpoint `GET /api/v1/prices`

-------------------------------------------------- English --------------------------------------------------

Within the framework of energy communities, understanding the price of energy is essential for efficient resource management and economic self-sufficiency. The sale of energy surplus enables communities to self-finance, freeing them from relying solely on external subsidies. Additionally, this sale generates income that can be reinvested in improving local energy infrastructure and other community development projects.

Conluz allows daily access to energy prices by consulting the data provided by OMIE.

# OMIE
OMIE is the designated electricity market operator (NEMO, according to European terminology) for managing the daily and intraday electricity market in the Iberian Peninsula.

## Data synchronization
Conluz synchronizes with OMIE daily to obtain energy prices hourly. To achieve this, the application has a scheduled task (`org.lucoenergia.conluz.infrastructure.price.sync.SyncDailyPricesJob`) that every day at 6:00 AM makes a call to [www.omie.es](https://www.omie.es/) to download the hourly prices for that day. These prices are stored in the Influx database so that they can be queried later through the API.

![OMIE prices sync sequence drawio](https://github.com/lucoenergia/conluz/assets/4686378/e9447802-53c4-4860-bd11-606aab0efdb9)

The prices can subsequently be accessed through the endpoint `GET /api/v1/prices`.
