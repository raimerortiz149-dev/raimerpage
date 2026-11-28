
<script>
	import ModuloSolicitudes from '../../../../lib/ModuloSolicitudes.svelte';

	const estados = ['Pendiente', 'En proceso'];
</script>

<ModuloSolicitudes
	titulo="Servicios en proceso"
	descripcion="Consulta los trabajos pendientes y los que se encuentran en proceso."
	{estados}
/>
