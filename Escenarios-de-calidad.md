<P align="justify">Con toda la información anteriormente procesada, de atributos de calidad y stakeholder se definen escenarios de calidad que influirán en la arquitectura. Los escenarios de calidad son una representación los requisitos no funcionales establecidos para un determinado atributo de calidad; los comúnmente definidos son: disponibilidad, modificalidad, rendimiento, seguridad, testabilidad y usabilidad.</P>

###Escenarios de disponibilidad:

<P align="justify">Referentes a fallos del sistema, cuando y como debe garantizarse los servicios de la aplicación. El entorno de la aplicación aún no está definido, no se conoce si la aplicación va a ser de escritorio o un sistema web distribuido con múltiples jugadores en red; nos plantaremos ambos entornos de despliegue.</P>

<TABLE ALIGN="CENTER">
	<TR>
		<TH>Escenario</TH>
		<TH>Fuente de estimulo</TH>
		<TH>Estimulo</TH>
                <TH>Artefacto</TH>
                <TH>Entorno</TH>
                <TH>Respuesta</TH>
                <TH>Medida de respuesta</TH>

	</TR>
	<TR>
		<TD>1</TD>
	    	<TD>Proceso de datos en gestor de base de datos preguntas</TD>
	    	<TD>Proceso de datos</TD>
                <TD>Data loader</TD>
                <TD>Explotación</TD>
                <TD>Tiempo efectivo de procesado</TD>
                <TD>Tiempo efectivo > 98%</TD>
	</TR>
	<TR>
		<TD>2</TD>
	    	<TD>Proceso de datos en lector de los bancos</TD>
                <TD>Actualización de datos</TD>
	    	<TD>Leader questions</TD>
                <TD>Explotación</TD>
                <TD>Tiempo efectivo de procesado</TD>
                <TD>Tiempo efectivo 80%</TD>
	</TR>
</TABLE>

###Escenarios de modificabilidad:

<P align="justify">¿Cuán modificable es el sistema? ¿Qué adaptabilidad soporta? Son preguntas que se buscan resolver en este apartado. </P>

<TABLE ALIGN="CENTER">
	<TR>
		<TH>Escenario</TH>
		<TH>Fuente de estimulo</TH>
		<TH>Estimulo</TH>
                <TH>Artefacto</TH>
                <TH>Entorno</TH>
                <TH>Respuesta</TH>
                <TH>Medida de respuesta</TH>

	</TR>
	<TR>
		<TD>3</TD>
	    	<TD>Formato de preguntas en el banco de datos</TD>
	    	<TD>Unidades de proceso</TD>
                <TD>Leader questions</TD>
                <TD>Explotación</TD>
                <TD>Numero de paquetes con nuevo formato de preguntas</TD>
                <TD>Efectividad de lectura en 85%</TD>
	</TR>
	<TR>
		<TD>4</TD>
	    	<TD>Sistema gestor de base de datos </TD>
                <TD>Cambio de versión en SGBD</TD>
	    	<TD>Data Loader</TD>
                <TD>Explotación</TD>
                <TD>Tiempo efectivo de procesado</TD>
                <TD>Tiempo efectivo 97%</TD>
	</TR>
</TABLE>

###Escenarios de rendimiento

<P align="justify">Representan las solicitudes, peticiones de los usuarios al sistema. </P>
<TABLE ALIGN="CENTER">
	<TR>
		<TH>Escenario</TH>
		<TH>Fuente de estimulo</TH>
		<TH>Estimulo</TH>
                <TH>Artefacto</TH>
                <TH>Entorno</TH>
                <TH>Respuesta</TH>
                <TH>Medida de respuesta</TH>

	</TR>
	<TR>
		<TD>5</TD>
	    	<TD>Paquetes de preguntas durante una partida del juego</TD>
	    	<TD>Rendimiento: número de paquetes procesados</TD>
                <TD>Data Loader</TD>
                <TD>Explotación</TD>
                <TD>6 paquetes de preguntas, máximo procesados en una partida</TD>
                <TD>Efectividad de carga del 100%</TD>
	</TR>
	<TR>
		<TD>6</TD>
	    	<TD>Nueva partida</TD>
                <TD>Inicio del juego</TD>
	    	<TD>Data Loader,  Leader Questions,<br> presentation Trivial y logical  Trivial </TD>
                <TD>Explotación</TD>
                <TD>Configuración de la partida, carga de datos <br> y algoritmos del juego</TD>
                <TD>Solicitudes aceptadas > 97%</TD>
	</TR>
</TABLE>
