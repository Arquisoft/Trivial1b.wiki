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
	    	<TD>Interna <br> Gestor de base de datos</TD>
	    	<TD>Proceso de datos</TD>
                <TD>Data loader</TD>
                <TD>Explotación</TD>
                <TD>Tiempo efectivo de procesado</TD>
                <TD>Tiempo efectivo > 98%</TD>
	</TR>
	<TR>
		<TD>2</TD>
	    	<TD>Externa <br>Lector de banco de preguntas</TD>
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
	    	<TD>Responsables de NoGame <br>Nuevo formato de preguntas en el banco</TD>
	    	<TD>Unidades de proceso <br> Agregar capacidad de proceso de formatos</TD>
                <TD>Leader questions</TD>
                <TD>Explotación</TD>
                <TD>Numero de paquetes con nuevo formato de preguntas</TD>
                <TD>Efectividad de lectura en 85%</TD>
	</TR>
	<TR>
		<TD>4</TD>
	    	<TD>Desarrolladores del proyecto <br> Sistema gestor de base de datos </TD>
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
	    	<TD>Externa <br> Usuarios</TD>
	    	<TD>Número de paquetes procesados</TD>
                <TD>Data Loader</TD>
                <TD>Explotación</TD>
                <TD>Cambio de parámetros en selección de preguntas de los paquetes</TD>
                <TD>Efectividad de carga del 100%</TD>
	</TR>
	<TR>
		<TD>6</TD>
	    	<TD>Externa <br> Usuario</TD>
                <TD>Inicio del juego</TD>
	    	<TD>Data Loader,  Leader Questions,<br> presentation Trivial y logical  Trivial </TD>
                <TD>Explotación</TD>
                <TD>Configuración de la interfaz de presentación <br> y algoritmos del juego</TD>
                <TD>Solicitudes aceptadas > 97%</TD>
	</TR>
</TABLE>

### Escenarios de seguridad

Referentes a la confidencialidad, integridad, y auditoria.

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
		<TD>7</TD>
	    	<TD>Operaciones clave</TD>
	    	<TD>Operaciones de comunicación de datos,<br> interacción con la app</TD>
                <TD>Trivial logical</TD>
                <TD>Explotación</TD>
                <TD>Envío de datos a log</TD>
                <TD>Envía un resumen de las partidas</TD>
	</TR>
	
</TABLE>

###Escenarios de testeabilidad 

Test y pruebas del correcto funcionamiento de la app.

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
		<TD>8</TD>
	    	<TD>Desarrolladores del proyecto</TD>
	    	<TD>Análisis carga de paquetes de preguntas</TD>
                <TD>Leader questions</TD>
                <TD>Desarrollo</TD>
                <TD>Éxito en la carga de los paquetes solicitados o fracaso si no</TD>
                <TD>Carga con éxito en 95% de las peticiones</TD>
	</TR>
        <TR>
		<TD>9</TD>
	    	<TD>Desarrolladores del proyecto</TD>
	    	<TD>Registro en la base de datos de los paquetes de preguntas</TD>
                <TD>Data loader</TD>
                <TD>Desarrollo</TD>
                <TD>Éxito en registro si se cumple las propiedades ACID en la base de datos creada</TD>
                <TD>Probabilidad de efectividad del 92%</TD>
	</TR>
        <TR>
		<TD>10</TD>
	    	<TD>Desarrolladores del proyecto y Usuario</TD>
	    	<TD>Control de la puntuación, aciertos, fallos y tiempo de juego</TD>
                <TD>Trivial logical</TD>
                <TD>Desarrollo y Explotación</TD>
                <TD>Éxito si calcula correctamente las estadísticas del usuario</TD>
                <TD>Probabilidad de efectividad del 97%</TD>
	</TR>
	
</TABLE>

###Escenarios de usabilidad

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
		<TD>11</TD>
	    	<TD>Usuarios</TD>
	    	<TD>Operaciones de comunicaciones, interacción</TD>
                <TD>Trivial presentation </TD>
                <TD>Explotación</TD>
                <TD>Letras de la presentación tamaño 14 para el grado normal,<br> de tamaño 11 grado pequeño y            <br> tamaño 18 grado grande</TD>
                <TD>Atención al 65% de los usuarios en general, <br> por restricciones visuales</TD>
	</TR>
	
</TABLE>

