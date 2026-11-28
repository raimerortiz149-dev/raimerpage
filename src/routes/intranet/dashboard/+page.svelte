<script>
	import { goto } from '$app/navigation';
	import { supabase } from '#lib/supabase.js';

	let cargando = $state(false);
	let mensaje = $state('');

	const modulos = [
	{
		numero: '01',
		titulo: 'Solicitudes de clientes',
		descripcion: 'Consulta las solicitudes recibidas y revisa sus detalles.',
		icono: 'solicitudes',
		estado: 'Disponible',
		ruta: '/intranet/dashboard/solicitudes'
	},
	{
		numero: '02',
		titulo: 'Servicios en proceso',
		descripcion: 'Consulta los trabajos pendientes y los que se encuentran en proceso.',
		icono: 'proceso',
		estado: 'Disponible',
		ruta: '/intranet/dashboard/proceso'
	},
	{
		numero: '03',
		titulo: 'Historial de servicios',
		descripcion: 'Consulta los servicios completados y cancelados.',
		icono: 'historial',
		estado: 'Disponible',
		ruta: '/intranet/dashboard/historial'
	}
];

	async function comprobarAcceso() {
		cargando = true;
		mensaje = '';

		const { data: { user }, error } = await supabase.auth.getUser();

		if (error || !user) {
			await goto('/intranet', { replaceState: true });
			return;
		}

		const { data: perfil, error: errorPerfil } = await supabase
			.from('clientes')
			.select('rol')
			.eq('id', user.id)
			.single();

		if (errorPerfil || perfil?.rol !== 'empleado') {
			mensaje = 'No tienes permisos para acceder a esta sección.';
			cargando = false;
			return;
		}

		cargando = false;
	}

	async function abrirModulo(ruta) {
		if (!ruta) return;

		await goto(ruta);
	}

	comprobarAcceso();
</script>

<svelte:head>
	<title>Panel de empleados | JonathanGSM</title>
	<meta
		name="description"
		content="Panel de trabajo interno de JonathanGSM."
	/>
</svelte:head>

{#if cargando}
	<div class="estado-carga">
		<div class="tarjeta-carga">
			<div class="loader" aria-hidden="true"></div>
			<span class="kicker-carga">JONATHANGSM • INTRANET</span>
			<p>Preparando tu espacio de trabajo...</p>
		</div>
	</div>
{:else}
	<div class="dashboard">
		<section class="bienvenida">
			<div class="bienvenida-contenido">
				<span class="etiqueta">
					<span class="punto" aria-hidden="true"></span>
					ÁREA DE EMPLEADOS
				</span>

				<h1>Panel de trabajo<span class="acento">.</span></h1>

				<p>
					Bienvenido a la plataforma interna de JonathanGSM.
					Desde aquí podrás acceder a las herramientas necesarias
					para gestionar tu trabajo.
				</p>
			</div>

			<div class="bienvenida-icono" aria-hidden="true">
				<span>J</span>
			</div>
		</section>

		{#if mensaje}
			<div class="mensaje-error" role="alert">
				{mensaje}
			</div>
		{/if}

		<section class="seccion-modulos">
			<div class="encabezado-seccion">
				<div>
					<span class="subtitulo">TU ESPACIO DE TRABAJO</span>
					<h2>Herramientas disponibles</h2>
					<p>Selecciona el módulo al que deseas acceder.</p>
				</div>
			</div>

			<div class="rejilla-modulos">
				{#each modulos as modulo}
					<article class="tarjeta-modulo">
						<div class="tarjeta-superior">
							<div class="icono-modulo" aria-hidden="true">
								{#if modulo.icono === 'solicitudes'}
									<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
										<path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z" />
										<polyline points="14 2 14 8 20 8" />
										<line x1="8" y1="13" x2="16" y2="13" />
										<line x1="8" y1="17" x2="13" y2="17" />
									</svg>
								{:else if modulo.icono === 'proceso'}
									<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
										<circle cx="12" cy="12" r="3" />
										<path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 0 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-4 0v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 0 1-2.83-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1 0-4h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 0 1 2.83-2.83l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 4 0v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 0 1 2.83 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 0 4h-.09a1.65 1.65 0 0 0-1.51 1z" />
									</svg>
								{:else}
									<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
										<path d="M22 19a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h5l2 3h9a2 2 0 0 1 2 2z" />
									</svg>
								{/if}
							</div>

							<span class:disponible={modulo.estado === 'Disponible'} class="estado">
								{modulo.estado}
							</span>
						</div>

						<span class="numero-modulo">MÓDULO {modulo.numero}</span>

						<h3>{modulo.titulo}</h3>

						<p>{modulo.descripcion}</p>

						<button
							type="button"
							class="boton-modulo"
							disabled={!modulo.ruta}
							onclick={() => abrirModulo(modulo.ruta)}
						>
							<span>{modulo.ruta ? 'Acceder al módulo' : 'En desarrollo'}</span>
							<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
								<line x1="5" y1="12" x2="19" y2="12" />
								<polyline points="12 5 19 12 12 19" />
							</svg>
						</button>
					</article>
				{/each}
			</div>
		</section>

		<section class="informacion">
			<div class="informacion-icono" aria-hidden="true">
				<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
					<circle cx="12" cy="12" r="10" />
					<line x1="12" y1="16" x2="12" y2="12" />
					<line x1="12" y1="8" x2="12.01" y2="8" />
				</svg>
			</div>

			<div>
				<h3>Información importante</h3>
				<p>
					Utiliza tu cuenta de empleado exclusivamente para las
					actividades relacionadas con JonathanGSM. Si tienes
					problemas de acceso, comunícate con el administrador.
				</p>
			</div>
		</section>

		<footer class="pie-dashboard">
			<span>JonathanGSM • Sistema interno</span>
			<span>Plataforma de gestión de empleados</span>
		</footer>
	</div>
{/if}

<style>
	.dashboard {
		width: 100%;
		color: #f8fafc;
	}

	.acento {
		color: #2589ff;
	}

	.bienvenida {
		position: relative;
		overflow: hidden;
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 24px;
		min-height: 220px;
		padding: 36px 40px;
		border-radius: 18px;
		background: linear-gradient(125deg, #0c1a33 0%, #070e1d 55%, #0b2247 100%);
		border: 1px solid rgba(56, 189, 248, 0.28);
		box-shadow: 0 22px 50px rgba(0, 0, 0, 0.45);
		color: #ffffff;
	}

	.bienvenida-contenido {
		position: relative;
		z-index: 1;
		max-width: 620px;
	}

	.etiqueta {
		display: inline-flex;
		align-items: center;
		gap: 8px;
		padding: 5px 11px;
		border-radius: 999px;
		background: rgba(0, 112, 243, 0.16);
		border: 1px solid rgba(56, 189, 248, 0.35);
		color: #38bdf8;
		font-size: 10.5px;
		font-weight: 700;
		letter-spacing: 1.6px;
	}

	.punto {
		width: 7px;
		height: 7px;
		border-radius: 50%;
		background: #34d399;
		box-shadow: 0 0 10px rgba(52, 211, 153, 0.75);
	}

	.bienvenida h1 {
		margin: 16px 0 10px;
		color: #ffffff;
		font-size: clamp(28px, 4vw, 38px);
		letter-spacing: -0.025em;
		line-height: 1.12;
	}

	.bienvenida p {
		max-width: 540px;
		margin: 0;
		color: #94a3b8;
		font-size: 14px;
		line-height: 1.75;
	}

	.bienvenida-icono {
		width: 112px;
		height: 112px;
		flex-shrink: 0;
		display: grid;
		place-items: center;
		border: 1px solid rgba(56, 189, 248, 0.35);
		border-radius: 26px;
		background: rgba(0, 112, 243, 0.12);
		transform: rotate(7deg);
		box-shadow: 0 14px 32px rgba(0, 112, 243, 0.2);
	}

	.bienvenida-icono span {
		color: #38bdf8;
		font-size: 64px;
		font-weight: 900;
		line-height: 1;
	}

	.seccion-modulos {
		margin-top: 40px;
	}

	.subtitulo {
		display: inline-block;
		color: #38bdf8;
		font-size: 10.5px;
		font-weight: 800;
		letter-spacing: 1.6px;
	}

	.encabezado-seccion h2 {
		margin: 8px 0 6px;
		color: #ffffff;
		font-size: 24px;
		letter-spacing: -0.02em;
	}

	.encabezado-seccion p {
		margin: 0;
		color: #94a3b8;
		font-size: 13.5px;
	}

	.rejilla-modulos {
		display: grid;
		grid-template-columns: repeat(3, minmax(0, 1fr));
		gap: 18px;
		margin-top: 24px;
	}

	.tarjeta-modulo {
		display: flex;
		flex-direction: column;
		min-height: 250px;
		padding: 24px;
		border: 1px solid rgba(148, 163, 184, 0.16);
		border-radius: 15px;
		background: linear-gradient(170deg, rgba(12, 21, 39, 0.92) 0%, rgba(7, 12, 23, 0.96) 100%);
		transition: transform 0.2s ease, border-color 0.2s ease, box-shadow 0.2s ease;
	}

	.tarjeta-modulo:hover {
		transform: translateY(-4px);
		border-color: rgba(56, 189, 248, 0.45);
		box-shadow: 0 16px 36px rgba(0, 0, 0, 0.45);
	}

	.tarjeta-superior {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 12px;
		margin-bottom: 22px;
	}

	.icono-modulo {
		width: 44px;
		height: 44px;
		display: grid;
		place-items: center;
		border-radius: 11px;
		background: rgba(0, 112, 243, 0.15);
		border: 1px solid rgba(56, 189, 248, 0.32);
		color: #38bdf8;
	}

	.icono-modulo svg {
		width: 21px;
		height: 21px;
	}

	.estado {
		padding: 6px 11px;
		border-radius: 999px;
		background: rgba(148, 163, 184, 0.12);
		border: 1px solid rgba(148, 163, 184, 0.2);
		color: #94a3b8;
		font-size: 11px;
		font-weight: 700;
		white-space: nowrap;
	}

	.estado.disponible {
		background: rgba(34, 197, 94, 0.14);
		border-color: rgba(74, 222, 128, 0.3);
		color: #4ade80;
	}

	.numero-modulo {
		color: #64748b;
		font-size: 10.5px;
		font-weight: 800;
		letter-spacing: 1.2px;
	}

	.tarjeta-modulo h3 {
		margin: 8px 0;
		color: #ffffff;
		font-size: 17px;
	}

	.tarjeta-modulo p {
		margin: 0 0 22px;
		color: #94a3b8;
		font-size: 13px;
		line-height: 1.7;
	}

	.boton-modulo {
		width: 100%;
		margin-top: auto;
		padding: 12px 14px;
		display: flex;
		align-items: center;
		justify-content: space-between;
		border: 0;
		border-radius: 10px;
		background: #0070f3;
		color: #ffffff;
		cursor: pointer;
		font-size: 12.5px;
		font-weight: 600;
		box-shadow: 0 8px 20px rgba(0, 112, 243, 0.28);
		transition: background-color 0.2s ease, transform 0.2s ease;
	}

	.boton-modulo svg {
		width: 16px;
		height: 16px;
	}

	.boton-modulo:hover:not(:disabled) {
		background: #1d84ff;
		transform: translateY(-1px);
	}

	.boton-modulo:disabled {
		background: rgba(15, 23, 42, 0.85);
		border: 1px solid rgba(148, 163, 184, 0.14);
		color: #64748b;
		box-shadow: none;
		cursor: not-allowed;
	}

	.informacion {
		display: flex;
		align-items: flex-start;
		gap: 14px;
		margin-top: 28px;
		padding: 20px 22px;
		border: 1px solid rgba(56, 189, 248, 0.25);
		border-radius: 14px;
		background: rgba(11, 22, 42, 0.85);
	}

	.informacion-icono {
		width: 38px;
		height: 38px;
		border-radius: 10px;
		flex-shrink: 0;
		display: grid;
		place-items: center;
		background: rgba(0, 112, 243, 0.15);
		color: #38bdf8;
	}

	.informacion-icono svg {
		width: 19px;
		height: 19px;
	}

	.informacion h3 {
		margin: 0 0 6px;
		color: #ffffff;
		font-size: 14px;
	}

	.informacion p {
		margin: 0;
		color: #94a3b8;
		font-size: 12.5px;
		line-height: 1.7;
	}

	.pie-dashboard {
		display: flex;
		justify-content: space-between;
		gap: 12px;
		margin-top: 40px;
		padding-top: 18px;
		border-top: 1px solid rgba(148, 163, 184, 0.14);
		color: #64748b;
		font-size: 11.5px;
	}

	.estado-carga {
		min-height: 380px;
		display: flex;
		align-items: center;
		justify-content: center;
		padding: 24px;
		color: #cbd5e1;
		font-size: 13.5px;
	}

	.tarjeta-carga {
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 12px;
		padding: 32px 28px;
		border-radius: 16px;
		background: #0b1220;
		border: 1px solid rgba(56, 189, 248, 0.25);
		box-shadow: 0 20px 45px rgba(0, 0, 0, 0.45);
	}

	.kicker-carga {
		color: #38bdf8;
		font-size: 11px;
		font-weight: 700;
		letter-spacing: 1.8px;
	}

	.tarjeta-carga p {
		margin: 0;
		color: #e2e8f0;
	}

	.loader {
		width: 32px;
		height: 32px;
		border: 3px solid rgba(56, 189, 248, 0.2);
		border-top-color: #2589ff;
		border-radius: 50%;
		animation: girar 0.8s linear infinite;
	}

	.mensaje-error {
		margin-top: 20px;
		padding: 14px 18px;
		border: 1px solid rgba(239, 68, 68, 0.38);
		border-radius: 11px;
		background: rgba(127, 29, 29, 0.3);
		color: #fca5a5;
		font-size: 13.5px;
	}

	@keyframes girar {
		to {
			transform: rotate(360deg);
		}
	}

	@media (max-width: 900px) {
		.rejilla-modulos {
			grid-template-columns: repeat(2, minmax(0, 1fr));
		}
	}

	@media (max-width: 600px) {
		.bienvenida {
			min-height: 190px;
			padding: 24px;
		}

		.bienvenida-icono {
			width: 66px;
			height: 66px;
			border-radius: 16px;
		}

		.bienvenida-icono span {
			font-size: 38px;
		}f

		.rejilla-modulos {
			grid-template-columns: 1fr;
		}

		.pie-dashboard {
			flex-direction: column;
		}
	}
</style>