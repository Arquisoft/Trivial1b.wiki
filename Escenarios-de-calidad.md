<P align="justify">Con toda la información anteriormente procesada, de atributos de calidad y stakeholder se definen escenarios de calidad que influirán en la arquitectura. Los escenarios de calidad son una representación los requisitos no funcionales establecidos para un determinado atributo de calidad; los comúnmente definidos son: disponibilidad, modificalidad, rendimiento, seguridad, testabilidad y usabilidad.</P>

###Escenarios de disponibilidad:

<P align="justify">Referentes a fallos del sistema, cuando y como debe garantizarse los servicios de la aplicación. El entorno de la aplicación aún no está definido, no se conoce si la aplicación va a ser de escritorio o un sistema web distribuido con múltiples jugadores en red; nos plantaremos ambos entornos de despliegue.</P>

<P align="justify">Escenario 1. Cuando la aplicación está en explotación se realiza la consulta a la base de datos que nos retornará lotes de preguntas según un algoritmo de selección que depende de las categorías seleccionadas por el usuario y el orden aleatorio de las mismas en una partida; esta descarga de datos la realiza el componente llamado Data Loader (en él está contenida la lógica de CRUD, y las consultas a la base de datos), se hace por lotes para que el tiempo de respuesta entre pregunta y pregunta sea de 2 a 4 milisegundos durante la partida; la respuesta del componente debe ser efectiva en un 98% de los casos y el usuario no se debe dar cuenta de posibles caídas de la aplicación ya que reintenta la conexión con la base de datos salvo el usuario aborte la partida que solicito iniciar.</P>

<P align="justify">Escenario 2. Aunque la aplicación esté en explotación el banco de preguntas se amplía o modifica constantemente, por tanto el usuario tiene la opción de actualizar el banco de preguntas instaladas en la aplicación, es una operación gestionada por el componente Leader Questions que se encarga de leer los datos nuevos o modificados de los bancos de preguntas, y almacenarlos en la base de datos local del sistema del usuario. </P>

<P align="justify">El tiempo de respuesta dependerá del tiempo efectivo de la operación con el bando de ancha de internet del usuario y el tamaño de los nuevos datos a descargar, sumado al tiempo de registro en la base de datos local (Leader Questions pide a Data Loader el registro de las preguntas en la base interna), su efectividad se medirá en que sea posible un 80% de las solicitudes ya que no impide usar el juego ni otros requisitos funcionales del sistema.</P>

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
                <TD>Tiempo efectivo \> 98%</TD>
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