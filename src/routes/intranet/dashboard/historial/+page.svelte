
<script>
	import ModuloSolicitudes from '../../../../lib/ModuloSolicitudes.svelte';

	const estados = ['Completada', 'Cancelada'];
</script>

<ModuloSolicitudes
	titulo="Historial de servicios"
	descripcion="Consulta los servicios completados y cancelados."
	{estados}
/>
