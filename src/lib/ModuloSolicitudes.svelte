
<script>
	import { onMount } from 'svelte';
	import { goto } from '$app/navigation';
	import { supabase } from '#lib/supabase.js';

	let { titulo, descripcion, estados } = $props();

	let solicitudes = $state([]);
	let cargando = $state(true);
	let error = $state('');
	let busqueda = $state('');

	let filtradas = $derived(
		solicitudes.filter((s) => {
			const texto = `${s.cliente?.nombre || ''} ${s.cliente?.email || ''} ${s.servicio || ''} ${s.descripcion || ''}`.toLowerCase();
			return texto.includes(busqueda.toLowerCase());
		})
	);

	async function cargar() {
		cargando = true;
		error = '';

		const { data: { user } } = await supabase.auth.getUser();

		if (!user) {
			await goto('/intranet');
			return;
		}

		const { data: perfil, error: errorPerfil } = await supabase
			.from('clientes')
			.select('rol')
			.eq('id', user.id)
			.single();

		if (errorPerfil || perfil?.rol !== 'empleado') {
			error = 'No tienes permisos para acceder a este módulo.';
			cargando = false;
			return;
		}

		const { data: clientes, error: errorClientes } = await supabase
			.from('clientes')
			.select('id, nombre, email');

		if (errorClientes) {
			error = 'No se pudieron cargar los clientes.';
			cargando = false;
			return;
		}

		const { data, error: errorSolicitudes } = await supabase
			.from('solicitudes')
			.select('*')
			.in('estado', estados)
			.order('created_at', { ascending: false });

		if (errorSolicitudes) {
			error = 'No se pudieron cargar las solicitudes. Revisa los permisos de la base de datos.';
			cargando = false;
			return;
		}

		solicitudes = (data || []).map((s) => ({
			...s,
			cliente: clientes.find((c) => c.id === s.cliente_id)
		}));

		cargando = false;
	}

	function fecha(valor) {
		if (!valor) return 'Sin fecha';
		return new Date(valor).toLocaleDateString('es-DO', {
			day: '2-digit',
			month: 'long',
			year: 'numeric'
		});
	}

	onMount(cargar);
</script>

<svelte:head>
	<title>{titulo} | JonathanGSM</title>
</svelte:head>

<div class="pagina">
	<a href="/intranet/dashboard" class="volver">← Volver al panel</a>

	<header>
		<span>JONATHANGSM • INTRANET</span>
		<h1>{titulo}<b>.</b></h1>
		<p>{descripcion}</p>
	</header>

	<div class="resumen">
		<div>
			<strong>{solicitudes.length}</strong>
			<span>Registros encontrados</span>
		</div>
	</div>

	<input
		bind:value={busqueda}
		placeholder="Buscar por cliente, servicio o descripción..."
		aria-label="Buscar solicitudes"
	/>

	{#if cargando}
		<p class="mensaje">Cargando información...</p>
	{:else if error}
		<p class="error">{error}</p>
	{:else if filtradas.length === 0}
		<div class="vacio">
			<h2>No hay registros</h2>
			<p>No se encontraron solicitudes en esta sección.</p>
		</div>
	{:else}
		<div class="lista">
			{#each filtradas as solicitud (solicitud.id)}
				<article class="tarjeta">
					<div class="superior">
						<span class="servicio">{solicitud.servicio || 'Servicio sin nombre'}</span>
						<span class="estado">{solicitud.estado}</span>
					</div>

					<h2>{solicitud.cliente?.nombre || 'Cliente no disponible'}</h2>
					<p class="correo">{solicitud.cliente?.email || ''}</p>
					<p>{solicitud.descripcion || 'Sin descripción.'}</p>

					<div class="fecha">
						Fecha de solicitud: {fecha(solicitud.created_at)}
					</div>
				</article>
			{/each}
		</div>
	{/if}
</div>

<style>
	.pagina { max-width: 1100px; margin: auto; padding: 30px 20px; color: #f8fafc; }
	.volver { color: #38bdf8; text-decoration: none; font-size: 13px; }
	header { margin: 35px 0 25px; }
	header > span { color: #38bdf8; font-size: 11px; font-weight: 800; letter-spacing: 1.5px; }
	header h1 { margin: 10px 0; font-size: clamp(28px, 4vw, 38px); }
	header h1 b { color: #2589ff; }
	header p, .tarjeta p { color: #94a3b8; line-height: 1.6; }
	.resumen { margin-bottom: 20px; }
	.resumen div { display: inline-flex; flex-direction: column; gap: 4px; padding: 17px 22px; border: 1px solid #26364d; border-radius: 12px; background: #0b1628; }
	.resumen strong { color: #38bdf8; font-size: 25px; }
	.resumen span { color: #94a3b8; font-size: 12px; }
	input { box-sizing: border-box; width: 100%; padding: 14px 16px; margin-bottom: 22px; border: 1px solid #334155; border-radius: 10px; background: #0b1220; color: white; outline: none; }
	input:focus { border-color: #2589ff; }
	.lista { display: grid; gap: 14px; }
	.tarjeta { padding: 22px; border: 1px solid #26364d; border-radius: 13px; background: #0b1628; }
	.superior { display: flex; justify-content: space-between; align-items: center; gap: 12px; flex-wrap: wrap; }
	.servicio { color: #38bdf8; font-size: 12px; font-weight: 800; text-transform: uppercase; }
	.estado { padding: 6px 10px; border-radius: 20px; background: #123653; color: #7dd3fc; font-size: 11px; }
	.tarjeta h2 { margin: 17px 0 2px; font-size: 17px; }
	.tarjeta .correo { margin: 0; font-size: 12px; }
	.tarjeta p { font-size: 13px; }
	.fecha { padding-top: 12px; border-top: 1px solid #26364d; color: #64748b; font-size: 11px; }
	.vacio, .mensaje, .error { padding: 30px; text-align: center; color: #94a3b8; background: #0b1628; border: 1px solid #26364d; border-radius: 12px; }
	.error { color: #fca5a5; }
	.vacio h2 { color: white; }
</style>
