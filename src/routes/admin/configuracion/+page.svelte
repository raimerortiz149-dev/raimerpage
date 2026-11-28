
<script>
	import { onMount } from 'svelte';
	import { goto } from '$app/navigation';
	import { supabase } from '#lib/supabase.js';

	let cargando = $state(true);
	let guardando = $state(false);
	let mensaje = $state('');
	let tipoMensaje = $state('success');

	let configuracion = $state({
		nombre_negocio: '',
		telefono: '',
		whatsapp: '',
		correo: '',
		direccion: '',
		horario_lunes_viernes: '',
		horario_sabado: '',
		horario_domingo: '',
		descripcion: ''
	});

	onMount(() => {
		cargarConfiguracion();
	});

	async function verificarAdministrador() {
		const { data: { user }, error: authError } =
			await supabase.auth.getUser();

		if (authError || !user) {
			await goto('/login');
			return false;
		}

		const { data: perfil, error } = await supabase
			.from('clientes')
			.select('rol')
			.eq('id', user.id)
			.single();

		if (error || perfil?.rol !== 'admin') {
			await goto('/login');
			return false;
		}

		return true;
	}

	async function cargarConfiguracion() {
		cargando = true;
		mensaje = '';

		try {
			const autorizado = await verificarAdministrador();

			if (!autorizado) return;

			const { data, error } = await supabase
				.from('configuracion_negocio')
				.select('*')
				.eq('id', 1)
				.single();

			if (error) throw error;

			configuracion = {
				nombre_negocio: data.nombre_negocio ?? '',
				telefono: data.telefono ?? '',
				whatsapp: data.whatsapp ?? '',
				correo: data.correo ?? '',
				direccion: data.direccion ?? '',
				horario_lunes_viernes: data.horario_lunes_viernes ?? '',
				horario_sabado: data.horario_sabado ?? '',
				horario_domingo: data.horario_domingo ?? '',
				descripcion: data.descripcion ?? ''
			};
		} catch (error) {
			console.error('Error cargando configuración:', error);
			mostrarMensaje(
				'No se pudo cargar la configuración. Intenta nuevamente.',
				'error'
			);
		} finally {
			cargando = false;
		}
	}

	function mostrarMensaje(texto, tipo = 'success') {
		mensaje = texto;
		tipoMensaje = tipo;
	}

	async function guardarCambios(event) {
		event.preventDefault();

		if (guardando) return;

		guardando = true;
		mensaje = '';

		try {
			const { error } = await supabase
				.from('configuracion_negocio')
				.update({
					nombre_negocio: configuracion.nombre_negocio.trim(),
					telefono: configuracion.telefono.trim(),
					whatsapp: configuracion.whatsapp.trim(),
					correo: configuracion.correo.trim(),
					direccion: configuracion.direccion.trim(),
					horario_lunes_viernes:
						configuracion.horario_lunes_viernes.trim(),
					horario_sabado: configuracion.horario_sabado.trim(),
					horario_domingo: configuracion.horario_domingo.trim(),
					descripcion: configuracion.descripcion.trim(),
					updated_at: new Date().toISOString()
				})
				.eq('id', 1);

			if (error) throw error;

			mostrarMensaje(
				'La configuración se guardó correctamente.',
				'success'
			);
		} catch (error) {
			console.error('Error guardando configuración:', error);
			mostrarMensaje(
				'No se pudieron guardar los cambios. Verifica tu conexión y permisos.',
				'error'
			);
		} finally {
			guardando = false;
		}
	}
</script>

<svelte:head>
	<title>Configuración | JonathanGSM</title>
	<meta
		name="description"
		content="Administra la información general de JonathanGSM."
	/>
</svelte:head>

<div class="config-page">
	<div class="page-header">
		<div>
			<span class="eyebrow">ADMINISTRACIÓN</span>
			<h1>Configuración</h1>
			<p>Administra la información general de tu negocio.</p>
		</div>

		<div class="header-icon">⚙</div>
	</div>

	{#if cargando}
		<div class="loading">
			<div class="spinner"></div>
			<p>Cargando configuración...</p>
		</div>
	{:else}
		{#if mensaje}
			<div class:success={tipoMensaje === 'success'} class:error={tipoMensaje === 'error'} class="notice">
				<span>{tipoMensaje === 'success' ? '✓' : '!'}</span>
				{mensaje}
			</div>
		{/if}

		<form onsubmit={guardarCambios}>
			<section class="config-card">
				<div class="section-heading">
					<div class="section-icon">▤</div>
					<div>
						<h2>Información del negocio</h2>
						<p>Datos principales que identifican a JonathanGSM.</p>
					</div>
				</div>

				<div class="fields">
					<div class="field full">
						<label for="nombre">Nombre del negocio</label>
						<input
							id="nombre"
							bind:value={configuracion.nombre_negocio}
							placeholder="JonathanGSM"
							required
						/>
					</div>

					<div class="field full">
						<label for="descripcion">Descripción del negocio</label>
						<textarea
							id="descripcion"
							bind:value={configuracion.descripcion}
							rows="3"
							placeholder="Describe los servicios que ofrece tu negocio..."
						></textarea>
					</div>
				</div>
			</section>

			<section class="config-card">
				<div class="section-heading">
					<div class="section-icon">☎</div>
					<div>
						<h2>Contacto</h2>
						<p>Información para que los clientes puedan comunicarse.</p>
					</div>
				</div>

				<div class="fields">
					<div class="field">
						<label for="telefono">Teléfono</label>
						<input
							id="telefono"
							type="tel"
							bind:value={configuracion.telefono}
							placeholder="829-323-5909"
						/>
					</div>

					<div class="field">
						<label for="whatsapp">WhatsApp</label>
						<input
							id="whatsapp"
							type="tel"
							bind:value={configuracion.whatsapp}
							placeholder="829-323-5909"
						/>
					</div>

					<div class="field full">
						<label for="correo">Correo electrónico</label>
						<input
							id="correo"
							type="email"
							bind:value={configuracion.correo}
							placeholder="contacto@jonathangsm.com"
						/>
					</div>
				</div>
			</section>

			<section class="config-card">
				<div class="section-heading">
					<div class="section-icon">⌖</div>
					<div>
						<h2>Ubicación</h2>
						<p>Dirección física del establecimiento.</p>
					</div>
				</div>

				<div class="fields">
					<div class="field full">
						<label for="direccion">Dirección del negocio</label>
						<input
							id="direccion"
							bind:value={configuracion.direccion}
							placeholder="Villa Sombrero, Baní, República Dominicana"
						/>
					</div>
				</div>
			</section>

			<section class="config-card">
				<div class="section-heading">
					<div class="section-icon">◷</div>
					<div>
						<h2>Horarios de atención</h2>
						<p>Establece los horarios en los que atiende el negocio.</p>
					</div>
				</div>

				<div class="fields">
					<div class="field">
						<label for="semana">Lunes a viernes</label>
						<input
							id="semana"
							bind:value={configuracion.horario_lunes_viernes}
							placeholder="8:00 AM - 6:00 PM"
						/>
					</div>

					<div class="field">
						<label for="sabado">Sábados</label>
						<input
							id="sabado"
							bind:value={configuracion.horario_sabado}
							placeholder="8:00 AM - 5:00 PM"
						/>
					</div>

					<div class="field">
						<label for="domingo">Domingos</label>
						<input
							id="domingo"
							bind:value={configuracion.horario_domingo}
							placeholder="Cerrado"
						/>
					</div>
				</div>
			</section>

			<div class="form-footer">
				<p>Los cambios se guardarán directamente en Supabase.</p>

				<button type="submit" disabled={guardando}>
					{#if guardando}
						<span class="button-spinner"></span>
						Guardando...
					{:else}
						<span>✓</span>
						Guardar cambios
					{/if}
				</button>
			</div>
		</form>
	{/if}
</div>

<style>
	.config-page {
		max-width: 1100px;
		margin: 0 auto;
		padding: 35px;
		color: #e8edf5;
	}

	.page-header {
		display: flex;
		justify-content: space-between;
		align-items: center;
		margin-bottom: 30px;
	}

	.eyebrow {
		color: #5799f7;
		font-size: 11px;
		font-weight: 800;
		letter-spacing: 2px;
	}

	h1 {
		font-size: 30px;
		margin: 9px 0;
		font-weight: 750;
	}

	.page-header p,
	.section-heading p {
		color: #8793a7;
		font-size: 13px;
		margin: 0;
	}

	.header-icon {
		width: 52px;
		height: 52px;
		display: grid;
		place-items: center;
		border: 1px solid #263b58;
		border-radius: 14px;
		background: #14243a;
		color: #70a9ff;
		font-size: 25px;
	}

	.config-card {
		background: #111d2d;
		border: 1px solid #263449;
		border-radius: 13px;
		padding: 25px;
		margin-bottom: 20px;
	}

	.section-heading {
		display: flex;
		align-items: center;
		gap: 14px;
		margin-bottom: 25px;
	}

	.section-icon {
		width: 42px;
		height: 42px;
		display: grid;
		place-items: center;
		flex-shrink: 0;
		background: #192f4b;
		color: #75aaff;
		border-radius: 10px;
		font-size: 20px;
	}

	h2 {
		font-size: 16px;
		margin: 0 0 5px;
		font-weight: 700;
	}

	.fields {
		display: grid;
		grid-template-columns: repeat(2, minmax(0, 1fr));
		gap: 20px;
	}

	.field {
		display: flex;
		flex-direction: column;
		gap: 9px;
		min-width: 0;
	}

	.field.full {
		grid-column: 1 / -1;
	}

	label {
		color: #c4ccda;
		font-size: 12px;
		font-weight: 650;
	}

	input,
	textarea {
		width: 100%;
		box-sizing: border-box;
		background: #0c1726;
		border: 1px solid #304158;
		border-radius: 8px;
		padding: 12px 14px;
		color: #edf3fc;
		font: inherit;
		font-size: 13px;
		outline: none;
		transition: border-color 0.2s, box-shadow 0.2s;
	}

	input:focus,
	textarea:focus {
		border-color: #428cf5;
		box-shadow: 0 0 0 3px #428cf51c;
	}

	input::placeholder,
	textarea::placeholder {
		color: #64748b;
	}

	textarea {
		resize: vertical;
		min-height: 85px;
	}

	.form-footer {
		display: flex;
		justify-content: space-between;
		align-items: center;
		gap: 15px;
		padding: 10px 0 25px;
	}

	.form-footer p {
		color: #8793a7;
		font-size: 12px;
	}

	button {
		display: flex;
		align-items: center;
		justify-content: center;
		gap: 9px;
		background: #2878e9;
		color: white;
		border: none;
		border-radius: 8px;
		padding: 13px 20px;
		font-size: 13px;
		font-weight: 700;
		cursor: pointer;
		transition: background 0.2s;
	}

	button:hover:not(:disabled) {
		background: #1765d1;
	}

	button:disabled {
		opacity: 0.65;
		cursor: not-allowed;
	}

	.notice {
		display: flex;
		align-items: center;
		gap: 10px;
		padding: 14px 16px;
		margin-bottom: 20px;
		border-radius: 9px;
		font-size: 13px;
	}

	.notice.success {
		background: #123527;
		border: 1px solid #246347;
		color: #8ce0b4;
	}

	.notice.error {
		background: #3b2025;
		border: 1px solid #71343e;
		color: #ffabb3;
	}

	.loading {
		min-height: 300px;
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		gap: 15px;
		color: #91a0b5;
		font-size: 13px;
	}

	.spinner,
	.button-spinner {
		width: 25px;
		height: 25px;
		border: 3px solid #304158;
		border-top-color: #5799f7;
		border-radius: 50%;
		animation: girar 0.8s linear infinite;
	}

	.button-spinner {
		width: 15px;
		height: 15px;
		border-width: 2px;
		border-color: #ffffff55;
		border-top-color: white;
	}

	@keyframes girar {
		to { transform: rotate(360deg); }
	}

	@media (max-width: 650px) {
		.config-page {
			padding: 20px 14px;
		}

		.fields {
			grid-template-columns: 1fr;
		}

		.field.full {
			grid-column: auto;
		}

		.config-card {
			padding: 18px;
		}

		.form-footer {
			align-items: stretch;
			flex-direction: column;
		}

		.form-footer button {
			width: 100%;
		}
	}
</style>
