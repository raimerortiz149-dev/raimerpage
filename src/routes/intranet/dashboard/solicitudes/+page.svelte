
<script>
	import { onMount } from 'svelte';
	import { goto } from '$app/navigation';
	import { supabase } from '#lib/supabase.js';

	let solicitudes = $state([]);
	let clientes = $state([]);
	let cargando = $state(true);
	let actualizando = $state('');
	let error = $state('');
	let busqueda = $state('');
	let filtroEstado = $state('Todos');
	let seleccionada = $state(null);

	const estados = ['Pendiente', 'En proceso', 'Completada', 'Cancelada'];

	let filtradas = $derived(
		solicitudes.filter((s) => {
			const texto = `${s.cliente?.nombre || ''} ${s.cliente?.email || ''} ${s.servicio || ''} ${s.descripcion || ''}`.toLowerCase();
			const coincideTexto = texto.includes(busqueda.toLowerCase());
			const coincideEstado = filtroEstado === 'Todos' || s.estado === filtroEstado;
			return coincideTexto && coincideEstado;
		})
	);

	async function cargarSolicitudes() {
		cargando = true;
		error = '';

		const { data: { user }, error: errorAuth } = await supabase.auth.getUser();

		if (errorAuth || !user) {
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

		const { data: datosClientes, error: errorClientes } = await supabase
			.from('clientes')
			.select('id, nombre, email, telefono');

		if (errorClientes) {
			error = 'No se pudieron cargar los datos de los clientes.';
			cargando = false;
			return;
		}

		clientes = datosClientes || [];

		const { data, error: errorSolicitudes } = await supabase
			.from('solicitudes')
			.select('*')
			.order('created_at', { ascending: false });

		if (errorSolicitudes) {
			error = 'No se pudieron cargar las solicitudes. Comprueba los permisos RLS.';
			cargando = false;
			return;
		}

		solicitudes = (data || []).map((s) => ({
			...s,
			cliente: clientes.find((c) => c.id === s.cliente_id)
		}));

		cargando = false;
	}

	async function cambiarEstado(id, nuevoEstado) {
		if (!estados.includes(nuevoEstado)) return;

		actualizando = id;
		error = '';

		const { error: errorUpdate } = await supabase
			.from('solicitudes')
			.update({ estado: nuevoEstado })
			.eq('id', id);

		if (errorUpdate) {
			error = 'No se pudo actualizar el estado. Comprueba los permisos de Supabase.';
			actualizando = '';
			return;
		}

		solicitudes = solicitudes.map((s) =>
			s.id === id ? { ...s, estado: nuevoEstado } : s
		);

		if (seleccionada?.id === id) {
			seleccionada = { ...seleccionada, estado: nuevoEstado };
		}

		actualizando = '';
	}

	function fecha(valor) {
		if (!valor) return 'Sin fecha';

		return new Date(valor).toLocaleDateString('es-DO', {
			day: '2-digit',
			month: 'long',
			year: 'numeric'
		});
	}

	onMount(cargarSolicitudes);
</script>

<svelte:head>
	<title>Solicitudes de clientes | JonathanGSM</title>
	<meta name="description" content="Gestión de solicitudes de clientes de JonathanGSM." />
</svelte:head>

<div class="pagina">
	<a href="/intranet/dashboard" class="volver">← Volver al panel</a>

	<header class="encabezado">
		<span class="etiqueta">JONATHANGSM • INTRANET</span>
		<h1>Solicitudes de clientes<span>.</span></h1>
		<p>Consulta las solicitudes recibidas y administra el estado de cada servicio.</p>
	</header>

	{#if error}
		<div class="alerta" role="alert">{error}</div>
	{/if}

	{#if cargando}
		<div class="vacio">Cargando solicitudes...</div>
	{:else}
		<section class="estadisticas">
			<div class="estadistica">
				<strong>{solicitudes.length}</strong>
				<span>Total de solicitudes</span>
			</div>
			<div class="estadistica">
				<strong>{solicitudes.filter(s => s.estado === 'Pendiente').length}</strong>
				<span>Pendientes</span>
			</div>
			<div class="estadistica">
				<strong>{solicitudes.filter(s => s.estado === 'En proceso').length}</strong>
				<span>En proceso</span>
			</div>
			<div class="estadistica">
				<strong>{solicitudes.filter(s => s.estado === 'Completada').length}</strong>
				<span>Completadas</span>
			</div>
		</section>

		<section class="contenedor">
			<div class="herramientas">
				<input
					bind:value={busqueda}
					placeholder="Buscar cliente o servicio..."
					aria-label="Buscar solicitudes"
				/>

				<select bind:value={filtroEstado} aria-label="Filtrar por estado">
					<option value="Todos">Todos los estados</option>
					{#each estados as estado}
						<option value={estado}>{estado}</option>
					{/each}
				</select>
			</div>

			{#if filtradas.length === 0}
				<div class="vacio">
					<h2>No hay solicitudes</h2>
					<p>No se encontraron registros con esos criterios.</p>
				</div>
			{:else}
				<div class="lista">
					{#each filtradas as solicitud (solicitud.id)}
						<article class="tarjeta">
							<div class="superior">
								<span class="servicio">{solicitud.servicio || 'Servicio sin nombre'}</span>
								<span class="estado">{solicitud.estado || 'Sin estado'}</span>
							</div>

							<h2>{solicitud.cliente?.nombre || 'Cliente no disponible'}</h2>
							<p class="correo">{solicitud.cliente?.email || 'Sin correo'}</p>

							<p class="descripcion">
								{solicitud.descripcion || 'Sin descripción.'}
							</p>

							<div class="fecha">
								Fecha: {fecha(solicitud.created_at)}
							</div>

							<div class="acciones">
								<button onclick={() => seleccionada = solicitud}>
									Ver detalles
								</button>

								<select
									value={solicitud.estado}
									disabled={actualizando === solicitud.id}
									aria-label="Cambiar estado de la solicitud"
									onchange={(e) => cambiarEstado(solicitud.id, e.currentTarget.value)}
								>
									{#each estados as estado}
										<option value={estado}>{estado}</option>
									{/each}
								</select>
							</div>

							{#if actualizando === solicitud.id}
								<p class="actualizando">Actualizando estado...</p>
							{/if}
						</article>
					{/each}
				</div>
			{/if}
		</section>
	{/if}
</div>

{#if seleccionada}
	<div class="fondo-modal" role="presentation" onclick={(e) => {
		if (e.target === e.currentTarget) seleccionada = null;
	}}>
		<section class="modal" role="dialog" aria-modal="true" aria-labelledby="titulo-modal">
			<div class="modal-superior">
				<h2 id="titulo-modal">Detalles de la solicitud</h2>
				<button class="cerrar" onclick={() => seleccionada = null} aria-label="Cerrar">×</button>
			</div>

			<span class="campo">Cliente</span>
			<p>{seleccionada.cliente?.nombre || 'No disponible'}</p>

			<span class="campo">Correo electrónico</span>
			<p>{seleccionada.cliente?.email || 'No disponible'}</p>

			<span class="campo">Teléfono</span>
			<p>{seleccionada.cliente?.telefono || 'No disponible'}</p>

			<span class="campo">Servicio solicitado</span>
			<p>{seleccionada.servicio || 'No especificado'}</p>

			<span class="campo">Descripción</span>
			<p>{seleccionada.descripcion || 'Sin descripción.'}</p>

			<span class="campo">Fecha</span>
			<p>{fecha(seleccionada.created_at)}</p>

			<button class="cerrar-modal" onclick={() => seleccionada = null}>Cerrar detalles</button>
		</section>
	</div>
{/if}

<style>
	.pagina { max-width: 1150px; margin: auto; padding: 30px 20px; color: #f8fafc; }
	.volver { color: #38bdf8; text-decoration: none; font-size: 13px; }
	.encabezado { margin: 34px 0 28px; }
	.etiqueta { color: #38bdf8; font-size: 11px; font-weight: 800; letter-spacing: 1.5px; }
	.encabezado h1 { margin: 12px 0 8px; font-size: clamp(27px, 4vw, 38px); }
	.encabezado h1 span { color: #2589ff; }
	.encabezado p { color: #94a3b8; font-size: 14px; }
	.estadisticas { display: grid; grid-template-columns: repeat(4, 1fr); gap: 14px; margin-bottom: 24px; }
	.estadistica { display: flex; flex-direction: column; gap: 6px; padding: 19px; background: #0b1628; border: 1px solid #26364d; border-radius: 12px; }
	.estadistica strong { color: #38bdf8; font-size: 26px; }
	.estadistica span { color: #94a3b8; font-size: 12px; }
	.contenedor { padding: 22px; background: rgba(11, 18, 32, .65); border: 1px solid #26364d; border-radius: 15px; }
	.herramientas { display: flex; gap: 12px; margin-bottom: 22px; }
	input, select { min-width: 0; padding: 12px 14px; border: 1px solid #334155; border-radius: 9px; background: #0b1220; color: #e2e8f0; }
	input { flex: 1; }
	select { cursor: pointer; }
	.lista { display: grid; gap: 15px; }
	.tarjeta { padding: 21px; border: 1px solid #26364d; border-radius: 12px; background: #0b1628; }
	.superior { display: flex; justify-content: space-between; gap: 12px; flex-wrap: wrap; }
	.servicio { color: #38bdf8; font-size: 11px; font-weight: 800; text-transform: uppercase; }
	.estado { padding: 5px 10px; border-radius: 20px; background: #123653; color: #7dd3fc; font-size: 11px; }
	.tarjeta h2 { margin: 15px 0 3px; font-size: 17px; }
	.correo { margin: 0; color: #64748b; font-size: 12px; }
	.descripcion { color: #cbd5e1; font-size: 13px; line-height: 1.6; }
	.fecha { padding-top: 12px; border-top: 1px solid #26364d; color: #64748b; font-size: 11px; }
	.acciones { display: flex; gap: 10px; margin-top: 15px; flex-wrap: wrap; }
	.acciones button, .cerrar-modal { padding: 10px 15px; border: 0; border-radius: 8px; background: #0070f3; color: white; cursor: pointer; }
	.acciones select { flex: 1; }
	button:disabled { opacity: .5; cursor: not-allowed; }
	.actualizando { color: #38bdf8; font-size: 12px; }
	.vacio { padding: 35px 20px; text-align: center; color: #94a3b8; background: #0b1628; border: 1px solid #26364d; border-radius: 12px; }
	.vacio h2 { color: white; }
	.alerta { margin: 15px 0; padding: 14px; color: #fca5a5; background: #451a1a; border: 1px solid #7f1d1d; border-radius: 10px; }
	.fondo-modal { position: fixed; inset: 0; z-index: 100; display: grid; place-items: center; padding: 20px; background: rgba(0,0,0,.75); }
	.modal { width: min(100%, 500px); max-height: 85vh; overflow-y: auto; padding: 25px; border: 1px solid #334155; border-radius: 15px; background: #0b1628; color: #f8fafc; }
	.modal-superior { display: flex; justify-content: space-between; align-items: center; gap: 15px; margin-bottom: 20px; }
	.modal-superior h2 { font-size: 19px; }
	.cerrar { border: 0; background: transparent; color: white; font-size: 27px; cursor: pointer; }
	.campo { color: #38bdf8; font-size: 11px; font-weight: 700; text-transform: uppercase; }
	.modal p { margin: 5px 0 17px; color: #cbd5e1; font-size: 13px; overflow-wrap: anywhere; }
	.cerrar-modal { width: 100%; margin-top: 10px; }
	@media (max-width: 700px) {
		.estadisticas { grid-template-columns: repeat(2, 1fr); }
		.herramientas { flex-direction: column; }
		.contenedor { padding: 14px; }
	}
</style>
