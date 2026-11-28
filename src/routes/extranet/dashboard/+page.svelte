<script>
	import { onMount } from 'svelte';
	import { goto } from '$app/navigation';
	import { supabase } from '#lib/supabase.js';

	let usuario = $state(null);
	let solicitudes = $state([]);

	let cargando = $state(true);
	let enviando = $state(false);

	let servicio = $state('');
	let descripcion = $state('');

	let mensaje = $state('');
	let error = $state('');

	const serviciosDisponibles = [
		'Reparación de celulares',
		'Microsoldadura',
		'Copias e impresiones',
		'Digitación y digitalización',
		'Elaboración de contratos',
		'Plastificación',
		'Papelería'
	];

	onMount(() => {
		let componenteActivo = true;

		const { data: authListener } = supabase.auth.onAuthStateChange((evento) => {
			if (!componenteActivo) return;

			if (evento === 'SIGNED_OUT') {
				usuario = null;
				goto('/extranet', { replaceState: true });
			}
		});

		async function iniciarPortal() {
			try {
				const { data, error: errorUsuario } = await supabase.auth.getUser();

				if (!componenteActivo) return;

				if (errorUsuario || !data?.user) {
					await goto('/extranet', { replaceState: true });
					return;
				}

				usuario = data.user;

				const { data: perfil, error: errorPerfil } = await supabase
					.from('clientes')
					.select('rol')
					.eq('id', data.user.id)
					.single();

				if (!componenteActivo) return;

				if (errorPerfil || !perfil) {
					await supabase.auth.signOut();
					if (!componenteActivo) return;
					usuario = null;
					error = 'No se pudo verificar tu cuenta. Inicia sesión nuevamente.';
					return;
				}

				if (perfil.rol === 'admin') {
					await goto('/admin', { replaceState: true });
					return;
				}

				if (perfil.rol !== 'cliente') {
					await supabase.auth.signOut();
					if (!componenteActivo) return;
					usuario = null;
					error = 'Tu cuenta no tiene permiso para acceder a la Extranet.';
					return;
				}

				await cargarSolicitudes(data.user.id);
			} catch (err) {
				console.error('Error al iniciar el portal:', err);
				if (componenteActivo) {
					error = 'Ocurrió un problema al cargar tu cuenta.';
				}
			} finally {
				if (componenteActivo) cargando = false;
			}
		}

		async function cargarSolicitudes(clienteId) {
			const { data, error: errorConsulta } = await supabase
				.from('solicitudes')
				.select('id, cliente_id, servicio, descripcion, estado, created_at')
				.eq('cliente_id', clienteId)
				.order('created_at', { ascending: false });

			if (!componenteActivo) return;

			if (errorConsulta) {
				console.error('Error al consultar solicitudes:', errorConsulta);
				error = 'No se pudieron cargar tus solicitudes. Comprueba tu conexión e inténtalo otra vez.';
				return;
			}

			solicitudes = data ?? [];
		}

		iniciarPortal();

		return () => {
			componenteActivo = false;
			authListener.subscription.unsubscribe();
		};
	});

	async function actualizarLista() {
		if (!usuario) return;

		error = '';
		const { data, error: errorConsulta } = await supabase
			.from('solicitudes')
			.select('id, cliente_id, servicio, descripcion, estado, created_at')
			.eq('cliente_id', usuario.id)
			.order('created_at', { ascending: false });

		if (errorConsulta) {
			console.error(errorConsulta);
			error = 'No se pudieron actualizar tus solicitudes.';
			return;
		}

		solicitudes = data ?? [];
	}

	async function enviarSolicitud(event) {
		event.preventDefault();

		mensaje = '';
		error = '';

		if (!servicio) {
			error = 'Selecciona el servicio que necesitas.';
			return;
		}

		if (!descripcion.trim()) {
			error = 'Escribe una descripción de lo que necesitas.';
			return;
		}

		if (!usuario) {
			error = 'Tu sesión no está disponible. Inicia sesión nuevamente.';
			return;
		}

		enviando = true;

		try {
			const { error: errorInsercion } = await supabase
				.from('solicitudes')
				.insert({
					cliente_id: usuario.id,
					servicio,
					descripcion: descripcion.trim(),
					estado: 'Pendiente'
				});

			if (errorInsercion) {
				console.error('Error al crear solicitud:', errorInsercion);
				error = 'No se pudo enviar tu solicitud. Inténtalo nuevamente.';
				return;
			}

			servicio = '';
			descripcion = '';

			await actualizarLista();
			mensaje = 'Tu solicitud fue enviada correctamente.';
		} catch (err) {
			console.error('Error inesperado al enviar solicitud:', err);
			error = 'Ocurrió un error inesperado al enviar tu solicitud.';
		} finally {
			enviando = false;
		}
	}

	function obtenerEstado(estado) {
		const estados = {
			pendiente: 'Pendiente',
			en_proceso: 'En proceso',
			' en proceso': 'En proceso',
			completada: 'Completada',
			completado: 'Completada',
			cancelada: 'Cancelada'
		};

		const valor = String(estado ?? '').trim().toLowerCase();
		return estados[valor] ?? (valor ? valor.replaceAll('_', ' ') : 'Sin estado');
	}

	function claseEstado(estado) {
		const valor = String(estado ?? '').trim().toLowerCase();

		if (valor === 'completada' || valor === 'completado') return 'completada';
		if (valor === 'en_proceso' || valor === 'en proceso') return 'en-proceso';
		if (valor === 'cancelada') return 'cancelada';

		return 'pendiente';
	}

	function formatearFecha(fecha) {
		if (!fecha) return 'Fecha no disponible';

		const fechaParseada = new Date(fecha);
		if (Number.isNaN(fechaParseada.getTime())) return 'Fecha no disponible';

		return new Intl.DateTimeFormat('es-DO', {
			dateStyle: 'medium',
			timeStyle: 'short'
		}).format(fechaParseada);
	}
</script>

<svelte:head>
	<title>Mis solicitudes | JonathanGSM</title>
	<meta
		name="description"
		content="Consulta el estado de tus solicitudes y solicita servicios en JonathanGSM."
	/>
</svelte:head>

{#if cargando}
	<div class="pantalla-estado">
		<div class="tarjeta-estado-carga">
			<div class="indicador-carga" aria-hidden="true"></div>
			<span class="kicker-carga">JONATHANGSM • EXTRANET</span>
			<p>Verificando tu cuenta...</p>
		</div>
	</div>
{:else if error && !usuario}
	<div class="pantalla-estado">
		<div class="tarjeta-bloqueo">
			<div class="icono-alerta" aria-hidden="true">
				<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
					<circle cx="12" cy="12" r="10" />
					<line x1="12" y1="8" x2="12" y2="12" />
					<line x1="12" y1="16" x2="12.01" y2="16" />
				</svg>
			</div>
			<p class="mensaje-error-bloqueo">{error}</p>
			<button type="button" class="boton-primario" onclick={() => goto('/extranet')}>
				Ir al inicio de sesión
			</button>
		</div>
	</div>
{:else}
	<div class="portal-solicitudes">
		<header class="encabezado-portal">
			<div class="encabezado-texto">
				<div class="insignia-portal">
					<span class="punto-estado" aria-hidden="true"></span>
					<span>EXTRANET • JONATHANGSM</span>
				</div>
				<h1>Mis solicitudes</h1>
				<p class="subtitulo">
					Consulta tus solicitudes y solicita los servicios que necesitas.
				</p>
			</div>

			<button type="button" class="boton-actualizar" onclick={actualizarLista}>
				<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
					<polyline points="23 4 23 10 17 10" />
					<polyline points="1 20 1 14 7 14" />
					<path d="M3.51 9a9 9 0 0 1 14.85-3.36L23 10M1 14l4.64 4.36A9 9 0 0 0 20.49 15" />
				</svg>
				<span>Actualizar</span>
			</button>
		</header>

		{#if mensaje}
			<div class="aviso-estado exito" role="status">
				<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
					<path d="M22 11.08V12a10 10 0 1 1-5.93-9.14" />
					<polyline points="22 4 12 14.01 9 11.01" />
				</svg>
				<span>{mensaje}</span>
			</div>
		{/if}

		{#if error}
			<div class="aviso-estado error" role="alert">
				<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
					<circle cx="12" cy="12" r="10" />
					<line x1="12" y1="8" x2="12" y2="12" />
					<line x1="12" y1="16" x2="12.01" y2="16" />
				</svg>
				<span>{error}</span>
			</div>
		{/if}

		<div class="rejilla-portal">
			<section class="seccion-formulario" aria-labelledby="titulo-nueva-solicitud">
				<div class="cabecera-seccion">
					<div class="icono-seccion" aria-hidden="true">
						<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
							<path d="M12 5v14" />
							<path d="M5 12h14" />
						</svg>
					</div>
					<div>
						<p class="etiqueta">NUEVA SOLICITUD</p>
						<h2 id="titulo-nueva-solicitud">¿Qué servicio necesitas?</h2>
						<p class="descripcion-seccion">Completa los siguientes campos para enviarnos tu solicitud.</p>
					</div>
				</div>

				<form onsubmit={enviarSolicitud} class="formulario-solicitud">
					<div class="campo">
						<label for="servicio">Tipo de servicio</label>
						<div class="campo-control">
							<select id="servicio" bind:value={servicio} required>
								<option value="" disabled>Selecciona un servicio</option>
								{#each serviciosDisponibles as opcion}
									<option value={opcion}>{opcion}</option>
								{/each}
							</select>
						</div>
					</div>

					<div class="campo">
						<label for="descripcion">Descripción</label>
						<textarea
							id="descripcion"
							bind:value={descripcion}
							placeholder="Cuéntanos qué necesitas..."
							rows="5"
							maxlength="1500"
							required
						></textarea>
						<div class="pie-campo">
							<span class="ayuda-campo">Máximo 1500 caracteres.</span>
							<span class="contador-caracteres">{descripcion.length}/1500</span>
						</div>
					</div>

					<button class="boton-enviar" type="submit" disabled={enviando}>
						{#if enviando}
							<span class="spinner-boton" aria-hidden="true"></span>
							<span>Enviando solicitud...</span>
						{:else}
							<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
								<line x1="22" y1="2" x2="11" y2="13" />
								<polygon points="22 2 15 22 11 13 2 9 22 2" />
							</svg>
							<span>Enviar solicitud</span>
						{/if}
					</button>
				</form>
			</section>

			<section class="seccion-listado" aria-labelledby="titulo-historial">
				<div class="cabecera-listado">
					<div>
						<p class="etiqueta">HISTORIAL</p>
						<h2 id="titulo-historial">Solicitudes realizadas</h2>
						<p class="descripcion-seccion">Aquí puedes consultar el progreso de tus solicitudes.</p>
					</div>

					<span class="contador-solicitudes">{solicitudes.length} solicitudes</span>
				</div>

				{#if solicitudes.length === 0}
					<div class="estado-vacio">
						<div class="icono-vacio" aria-hidden="true">
							<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
								<path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z" />
								<polyline points="14 2 14 8 20 8" />
								<line x1="8" y1="13" x2="16" y2="13" />
								<line x1="8" y1="17" x2="13" y2="17" />
							</svg>
						</div>
						<h3>Aún no tienes solicitudes</h3>
						<p>
							Cuando envíes una solicitud, aparecerá aquí para que puedas consultar su estado.
						</p>
					</div>
				{:else}
					<div class="lista-solicitudes">
						{#each solicitudes as solicitud (solicitud.id)}
							<article class="tarjeta-solicitud">
								<div class="cabecera-tarjeta">
									<div class="meta-solicitud">
										<span class="numero-solicitud">Solicitud #{solicitud.id}</span>
										<h3>{solicitud.servicio}</h3>
									</div>

									<span class={`estado ${claseEstado(solicitud.estado)}`}>
										<span class="punto-badge" aria-hidden="true"></span>
										<span>{obtenerEstado(solicitud.estado)}</span>
									</span>
								</div>

								<p class="descripcion-solicitud">{solicitud.descripcion}</p>

								<div class="pie-solicitud">
									<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
										<circle cx="12" cy="12" r="10" />
										<polyline points="12 6 12 12 16 14" />
									</svg>
									<span>Enviada el {formatearFecha(solicitud.created_at)}</span>
								</div>
							</article>
						{/each}
					</div>
				{/if}
			</section>
		</div>
	</div>
{/if}

<style>
	:global(body) {
		margin: 0;
		background: #050811;
		color: #f8fafc;
	}

	.portal-solicitudes {
		width: min(1160px, calc(100% - 40px));
		margin: 0 auto;
		padding: 44px 0 80px;
		color: #e2e8f0;
	}

	.encabezado-portal {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 24px;
		padding: 28px 32px;
		border-radius: 18px;
		background: linear-gradient(135deg, rgba(13, 25, 48, 0.96) 0%, rgba(7, 13, 26, 0.96) 100%);
		border: 1px solid rgba(56, 189, 248, 0.22);
		box-shadow: 0 20px 50px rgba(0, 0, 0, 0.45);
		margin-bottom: 24px;
	}

	.insignia-portal {
		display: inline-flex;
		align-items: center;
		gap: 8px;
		padding: 6px 12px;
		border-radius: 999px;
		background: rgba(0, 112, 243, 0.14);
		border: 1px solid rgba(56, 189, 248, 0.35);
		color: #38bdf8;
		font-size: 0.72rem;
		font-weight: 700;
		letter-spacing: 0.12em;
		margin-bottom: 12px;
	}

	.punto-estado {
		width: 7px;
		height: 7px;
		border-radius: 50%;
		background: #38bdf8;
		box-shadow: 0 0 10px #38bdf8;
	}

	.etiqueta {
		margin: 0 0 6px;
		color: #38bdf8;
		font-size: 0.72rem;
		font-weight: 700;
		letter-spacing: 0.14em;
	}

	h1,
	h2,
	h3,
	p {
		margin-top: 0;
	}

	h1 {
		margin-bottom: 8px;
		color: #ffffff;
		font-size: clamp(1.95rem, 4.2vw, 2.65rem);
		letter-spacing: -0.03em;
		line-height: 1.12;
	}

	.subtitulo,
	.descripcion-seccion {
		margin-bottom: 0;
		color: #94a3b8;
		font-size: 0.95rem;
		line-height: 1.6;
	}

	.boton-actualizar,
	.boton-enviar,
	.boton-primario {
		display: inline-flex;
		align-items: center;
		justify-content: center;
		gap: 8px;
		border: 0;
		border-radius: 10px;
		font-weight: 650;
		font-size: 0.92rem;
		cursor: pointer;
		transition: transform 0.2s ease, background-color 0.2s ease, border-color 0.2s ease, box-shadow 0.2s ease;
	}

	.boton-actualizar {
		padding: 12px 18px;
		background: #0d1a30;
		border: 1px solid rgba(56, 189, 248, 0.35);
		color: #f8fafc;
		white-space: nowrap;
	}

	.boton-actualizar svg {
		width: 17px;
		height: 17px;
		color: #38bdf8;
	}

	.boton-actualizar:hover {
		background: #132544;
		border-color: #2589ff;
		transform: translateY(-1px);
	}

	.aviso-estado {
		display: flex;
		align-items: center;
		gap: 12px;
		margin-bottom: 22px;
		padding: 14px 18px;
		border-radius: 12px;
		font-size: 0.92rem;
		font-weight: 500;
	}

	.aviso-estado svg {
		width: 19px;
		height: 19px;
		flex-shrink: 0;
	}

	.aviso-estado.exito {
		border: 1px solid rgba(34, 197, 94, 0.35);
		background: rgba(20, 83, 45, 0.28);
		color: #86efac;
	}

	.aviso-estado.error {
		border: 1px solid rgba(239, 68, 68, 0.38);
		background: rgba(127, 29, 29, 0.3);
		color: #fca5a5;
	}

	.rejilla-portal {
		display: grid;
		grid-template-columns: minmax(320px, 430px) minmax(0, 1fr);
		gap: 24px;
		align-items: start;
	}

	.seccion-formulario,
	.seccion-listado {
		padding: 28px;
		border: 1px solid rgba(148, 163, 184, 0.16);
		border-radius: 16px;
		background: linear-gradient(170deg, rgba(12, 21, 39, 0.92) 0%, rgba(7, 12, 23, 0.95) 100%);
		box-shadow: 0 18px 40px rgba(0, 0, 0, 0.38);
	}

	.cabecera-seccion {
		display: flex;
		align-items: flex-start;
		gap: 14px;
		margin-bottom: 24px;
		padding-bottom: 18px;
		border-bottom: 1px solid rgba(148, 163, 184, 0.12);
	}

	.icono-seccion {
		width: 42px;
		height: 42px;
		border-radius: 11px;
		flex-shrink: 0;
		display: grid;
		place-items: center;
		background: rgba(0, 112, 243, 0.16);
		border: 1px solid rgba(56, 189, 248, 0.35);
		color: #38bdf8;
	}

	.icono-seccion svg {
		width: 20px;
		height: 20px;
	}

	.cabecera-listado {
		display: flex;
		align-items: flex-start;
		justify-content: space-between;
		gap: 16px;
		margin-bottom: 22px;
		padding-bottom: 18px;
		border-bottom: 1px solid rgba(148, 163, 184, 0.12);
	}

	h2 {
		margin-bottom: 5px;
		color: #ffffff;
		font-size: 1.32rem;
		letter-spacing: -0.02em;
	}

	.formulario-solicitud {
		display: flex;
		flex-direction: column;
	}

	.campo {
		display: flex;
		flex-direction: column;
		gap: 8px;
		margin-bottom: 20px;
	}

	.campo label {
		color: #f1f5f9;
		font-size: 0.9rem;
		font-weight: 600;
	}

	.campo select,
	.campo textarea {
		width: 100%;
		box-sizing: border-box;
		color-scheme: dark;
		border: 1px solid rgba(148, 163, 184, 0.24);
		border-radius: 10px;
		background: #060b16;
		color: #f8fafc;
		padding: 13px 14px;
		font: inherit;
		font-size: 0.94rem;
		outline: none;
		transition: border-color 0.2s ease, box-shadow 0.2s ease, background-color 0.2s ease;
	}

	.campo select:hover,
	.campo textarea:hover {
		border-color: rgba(56, 189, 248, 0.42);
	}

	.campo select:focus,
	.campo textarea:focus {
		border-color: #2589ff;
		background: #081020;
		box-shadow: 0 0 0 3px rgba(37, 137, 255, 0.2);
	}

	.campo textarea {
		resize: vertical;
		min-height: 125px;
		line-height: 1.55;
	}

	.campo textarea::placeholder {
		color: #64748b;
	}

	.pie-campo {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 12px;
	}

	.ayuda-campo,
	.contador-caracteres {
		color: #64748b;
		font-size: 0.78rem;
	}

	.boton-enviar,
	.boton-primario {
		width: 100%;
		padding: 13px 20px;
		background: #0070f3;
		color: #ffffff;
		box-shadow: 0 10px 24px rgba(0, 112, 243, 0.32);
	}

	.boton-enviar svg {
		width: 17px;
		height: 17px;
	}

	.boton-enviar:hover:not(:disabled),
	.boton-primario:hover {
		background: #1d84ff;
		transform: translateY(-1px);
	}

	.boton-enviar:disabled {
		cursor: not-allowed;
		opacity: 0.65;
	}

	.spinner-boton {
		width: 16px;
		height: 16px;
		border: 2px solid rgba(255, 255, 255, 0.35);
		border-top-color: #ffffff;
		border-radius: 50%;
		animation: girar 0.75s linear infinite;
	}

	.contador-solicitudes {
		padding: 7px 13px;
		border: 1px solid rgba(56, 189, 248, 0.28);
		border-radius: 999px;
		background: rgba(0, 112, 243, 0.12);
		color: #e2e8f0;
		font-size: 0.8rem;
		font-weight: 600;
		white-space: nowrap;
	}

	.estado-vacio {
		padding: 52px 24px;
		border: 1px dashed rgba(148, 163, 184, 0.26);
		border-radius: 14px;
		background: rgba(6, 11, 22, 0.45);
		text-align: center;
	}

	.icono-vacio {
		width: 54px;
		height: 54px;
		margin: 0 auto 16px;
		border-radius: 14px;
		display: grid;
		place-items: center;
		background: rgba(0, 112, 243, 0.14);
		border: 1px solid rgba(56, 189, 248, 0.3);
		color: #38bdf8;
	}

	.icono-vacio svg {
		width: 26px;
		height: 26px;
	}

	.estado-vacio h3 {
		margin-bottom: 8px;
		color: #f8fafc;
		font-size: 1.12rem;
	}

	.estado-vacio p {
		max-width: 420px;
		margin: 0 auto;
		color: #94a3b8;
		font-size: 0.92rem;
		line-height: 1.65;
	}

	.lista-solicitudes {
		display: grid;
		gap: 14px;
	}

	.tarjeta-solicitud {
		padding: 20px 22px;
		border: 1px solid rgba(148, 163, 184, 0.16);
		border-radius: 13px;
		background: rgba(6, 11, 22, 0.72);
		transition: transform 0.2s ease, border-color 0.2s ease, background-color 0.2s ease;
	}

	.tarjeta-solicitud:hover {
		transform: translateY(-2px);
		border-color: rgba(56, 189, 248, 0.45);
		background: rgba(10, 18, 34, 0.9);
	}

	.cabecera-tarjeta {
		display: flex;
		align-items: flex-start;
		justify-content: space-between;
		gap: 16px;
	}

	.numero-solicitud {
		display: inline-block;
		color: #38bdf8;
		font-size: 0.76rem;
		font-weight: 700;
		letter-spacing: 0.06em;
	}

	.meta-solicitud h3 {
		margin: 6px 0 0;
		color: #ffffff;
		font-size: 1.08rem;
		letter-spacing: -0.01em;
	}

	.estado {
		display: inline-flex;
		align-items: center;
		gap: 7px;
		padding: 6px 12px;
		border-radius: 999px;
		font-size: 0.76rem;
		font-weight: 700;
		white-space: nowrap;
	}

	.punto-badge {
		width: 6px;
		height: 6px;
		border-radius: 50%;
		background: currentColor;
	}

	.estado.pendiente {
		background: rgba(234, 179, 8, 0.14);
		border: 1px solid rgba(250, 204, 21, 0.28);
		color: #facc15;
	}

	.estado.en-proceso {
		background: rgba(0, 112, 243, 0.18);
		border: 1px solid rgba(56, 189, 248, 0.35);
		color: #38bdf8;
	}

	.estado.completada {
		background: rgba(34, 197, 94, 0.14);
		border: 1px solid rgba(74, 222, 128, 0.3);
		color: #4ade80;
	}

	.estado.cancelada {
		background: rgba(239, 68, 68, 0.14);
		border: 1px solid rgba(248, 113, 113, 0.3);
		color: #f87171;
	}

	.descripcion-solicitud {
		margin: 14px 0 16px;
		color: #cbd5e1;
		font-size: 0.93rem;
		line-height: 1.65;
		white-space: pre-wrap;
		overflow-wrap: anywhere;
	}

	.pie-solicitud {
		display: flex;
		align-items: center;
		gap: 7px;
		padding-top: 12px;
		border-top: 1px solid rgba(148, 163, 184, 0.12);
		color: #94a3b8;
		font-size: 0.8rem;
	}

	.pie-solicitud svg {
		width: 14px;
		height: 14px;
		color: #64748b;
		flex-shrink: 0;
	}

	.pantalla-estado {
		display: flex;
		min-height: 65vh;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		padding: 28px 20px;
		color: #cbd5e1;
		text-align: center;
	}

	.tarjeta-estado-carga,
	.tarjeta-bloqueo {
		width: 100%;
		max-width: 400px;
		padding: 32px 26px;
		border-radius: 16px;
		background: #0b1220;
		border: 1px solid rgba(56, 189, 248, 0.25);
		box-shadow: 0 20px 45px rgba(0, 0, 0, 0.45);
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 14px;
	}

	.kicker-carga {
		color: #38bdf8;
		font-size: 0.72rem;
		font-weight: 700;
		letter-spacing: 0.14em;
	}

	.tarjeta-estado-carga p {
		margin: 0;
		color: #e2e8f0;
		font-size: 0.96rem;
	}

	.icono-alerta {
		width: 48px;
		height: 48px;
		border-radius: 12px;
		display: grid;
		place-items: center;
		background: rgba(239, 68, 68, 0.14);
		border: 1px solid rgba(248, 113, 113, 0.35);
		color: #f87171;
	}

	.icono-alerta svg {
		width: 22px;
		height: 22px;
	}

	.mensaje-error-bloqueo {
		margin: 0;
		color: #fca5a5;
		font-size: 0.94rem;
		line-height: 1.6;
	}

	.indicador-carga {
		width: 34px;
		height: 34px;
		border: 3px solid rgba(56, 189, 248, 0.2);
		border-top-color: #2589ff;
		border-radius: 50%;
		animation: girar 0.8s linear infinite;
	}

	@keyframes girar {
		to {
			transform: rotate(360deg);
		}
	}

	@media (max-width: 960px) {
		.rejilla-portal {
			grid-template-columns: 1fr;
		}
	}

	@media (max-width: 650px) {
		.portal-solicitudes {
			width: min(100% - 28px, 1160px);
			padding: 28px 0 64px;
		}

		.encabezado-portal {
			padding: 22px 18px;
			flex-direction: column;
			align-items: flex-start;
		}

		.boton-actualizar {
			width: 100%;
		}

		.seccion-formulario,
		.seccion-listado {
			padding: 20px 16px;
		}

		.cabecera-listado,
		.cabecera-tarjeta {
			flex-direction: column;
			align-items: flex-start;
		}
	}
</style>