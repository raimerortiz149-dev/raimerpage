<script>
	import { onMount } from 'svelte';
	import { resolve } from '$app/paths';
	import { goto } from '$app/navigation';
	import { supabase } from '#lib/supabase.js';

	let email = $state('');
	let password = $state('');
	let cargando = $state(false);
	let verificando = $state(true);
	let mostrarPassword = $state(false);
	let error = $state('');

	function rutaSegunRol(rol) {
		switch (rol) {
			case 'admin':
				return '/admin';
			case 'cliente':
				return '/solicitudes';
			case 'proveedor':
				return '/extranet/dashboard';
			case 'empleado':
				return '/intranet/dashboard';
			default:
				return null;
		}
	}

	async function comprobarSesion() {
		try {
			const { data: { session }, error: sesionError } =
				await supabase.auth.getSession();

			if (sesionError) throw sesionError;

			if (!session?.user) {
				verificando = false;
				return;
			}

			const { data: perfil, error: perfilError } = await supabase
				.from('clientes')
				.select('rol')
				.eq('id', session.user.id)
				.single();

			if (perfilError) throw perfilError;

			const destino = rutaSegunRol(perfil.rol);

			if (destino) {
				await goto(destino, { replaceState: true });
			} else {
				error = 'Tu cuenta no tiene un rol válido asignado.';
				verificando = false;
			}
		} catch (e) {
			console.error('Error verificando sesión:', e);
			error = 'No se pudo verificar tu sesión. Inténtalo nuevamente.';
			verificando = false;
		}
	}

	onMount(() => {
		comprobarSesion();
	});

	async function iniciarSesion(event) {
		event.preventDefault();

		error = '';
		cargando = true;

		try {
			const { data, error: loginError } =
				await supabase.auth.signInWithPassword({
					email: email.trim(),
					password
				});

			if (loginError) throw loginError;

			const { data: perfil, error: perfilError } = await supabase
				.from('clientes')
				.select('rol')
				.eq('id', data.user.id)
				.single();

			if (perfilError) throw perfilError;

			if (perfil.rol !== 'empleado') {
				const destino = rutaSegunRol(perfil.rol);

				if (destino) {
					await goto(destino, { replaceState: true });
					return;
				}

				await supabase.auth.signOut();
				throw new Error('Esta cuenta no tiene un rol autorizado.');
			}

			await goto('/intranet/dashboard', { replaceState: true });
		} catch (e) {
			console.error('Error de acceso a Intranet:', e);

			if (
				e.message?.includes('Invalid login credentials')
			) {
				error = 'El correo o la contraseña son incorrectos.';
			} else {
				error = e.message || 'No se pudo iniciar sesión. Inténtalo nuevamente.';
			}
		} finally {
			cargando = false;
		}
	}
</script>

<svelte:head>
	<title>Intranet | JonathanGSM</title>
	<meta
		name="description"
		content="Acceso privado para empleados de JonathanGSM."
	/>
</svelte:head>

<section class="acceso-seccion">
	<div class="contenedor-acceso">
		<div class="panel-acceso">
			<div class="cabecera-acceso">
				<span class="insignia-acceso" aria-hidden="true">
					<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
						<rect x="3" y="11" width="18" height="11" rx="2" />
						<path d="M7 11V7a5 5 0 0 1 10 0v4" />
					</svg>
				</span>

				<span class="kicker">ÁREA INTERNA</span>

				<h1>Intranet<span class="acento">.</span></h1>

				<p class="subtitulo">
					Acceso exclusivo para el personal de JonathanGSM.
					Inicia sesión para acceder a tu espacio de trabajo.
				</p>
			</div>

			{#if verificando}
				<div class="estado-carga">
					<span class="spinner" aria-hidden="true"></span>
					<p>Verificando sesión...</p>
				</div>
			{:else}
				<form onsubmit={iniciarSesion} class="formulario">
					<div class="campo">
						<label for="email">Correo electrónico</label>
						<input
							id="email"
							type="email"
							bind:value={email}
							placeholder="empleado@jonathangsm.com"
							autocomplete="username"
							required
						/>
					</div>

					<div class="campo">
						<label for="password">Contraseña</label>

						<div class="contenedor-password">
							<input
								id="password"
								type={mostrarPassword ? 'text' : 'password'}
								bind:value={password}
								placeholder="Introduce tu contraseña"
								autocomplete="current-password"
								required
							/>

							<button
								type="button"
								class="btn-mostrar"
								onclick={() => mostrarPassword = !mostrarPassword}
								aria-label={mostrarPassword
									? 'Ocultar contraseña'
									: 'Mostrar contraseña'}
							>
								{#if mostrarPassword}
									<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
										<path d="M3 3l18 18" />
										<path d="M10.6 10.6a2 2 0 0 0 2.8 2.8" />
										<path d="M9.9 5.2A11 11 0 0 1 12 5c5 0 9 7 9 7a16 16 0 0 1-3 3.7" />
										<path d="M6.2 6.2C4.1 7.6 3 12 3 12s4 7 9 7a9 9 0 0 0 3-.5" />
									</svg>
								{:else}
									<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
										<path d="M2 12s3.6-7 10-7 10 7 10 7-3.6 7-10 7S2 12 2 12z" />
										<circle cx="12" cy="12" r="3" />
									</svg>
								{/if}
							</button>
						</div>
					</div>

					{#if error}
						<div class="alerta error" role="alert">
							{error}
						</div>
					{/if}

					<button
						class="btn-enviar"
						type="submit"
						disabled={cargando}
					>
						{#if cargando}
							<span class="spinner-btn" aria-hidden="true"></span>
							<span>Verificando acceso...</span>
						{:else}
							<span>Acceder a Intranet</span>
							<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
								<line x1="5" y1="12" x2="19" y2="12" />
								<polyline points="12 5 19 12 12 19" />
							</svg>
						{/if}
					</button>
				</form>
			{/if}

			<div class="nota-seguridad">
				<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
					<path d="M12 22s8-4 8-11V5l-8-3-8 3v6c0 7 8 11 8 11z" />
					<path d="m9 12 2 2 4-4" />
				</svg>
				<span>Acceso privado para empleados autorizados.</span>
			</div>

			<div class="pie-panel">
				<a href={resolve('/')} class="enlace-volver">
					<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
						<line x1="19" y1="12" x2="5" y2="12" />
						<polyline points="12 19 5 12 12 5" />
					</svg>
					<span>Volver al inicio</span>
				</a>
			</div>
		</div>
	</div>
</section>

<style>
	.acceso-seccion {
		min-height: 75vh;
		padding: 3.5rem 0 4.5rem;
		background: radial-gradient(
			circle at 50% 10%,
			rgba(0, 112, 243, 0.16),
			transparent 55%
		);
	}

	.contenedor-acceso {
		max-width: 1220px;
		margin: 0 auto;
		padding: 0 1.5rem;
		display: flex;
		justify-content: center;
	}

	.panel-acceso {
		width: 100%;
		max-width: 440px;
		box-sizing: border-box;
		background: linear-gradient(165deg, #0d172a 0%, #070c17 100%);
		border: 1px solid rgba(37, 137, 255, 0.32);
		border-radius: 18px;
		padding: 2.25rem 2rem;
		box-shadow: 0 24px 60px rgba(0, 0, 0, 0.55);
	}

	.cabecera-acceso {
		text-align: left;
	}

	.insignia-acceso {
		width: 46px;
		height: 46px;
		border-radius: 12px;
		display: grid;
		place-items: center;
		background: rgba(0, 112, 243, 0.14);
		border: 1px solid rgba(37, 137, 255, 0.38);
		color: #38bdf8;
		margin-bottom: 1.15rem;
	}

	.insignia-acceso svg {
		width: 21px;
		height: 21px;
	}

	.kicker {
		display: inline-block;
		color: #2589ff;
		font-size: 0.75rem;
		font-weight: 700;
		letter-spacing: 0.14em;
		margin-bottom: 0.4rem;
	}

	h1 {
		color: #ffffff;
		font-size: 1.85rem;
		line-height: 1.18;
		letter-spacing: -0.02em;
		margin: 0 0 0.5rem;
	}

	.acento {
		color: #2589ff;
	}

	.subtitulo {
		color: #94a3b8;
		font-size: 0.94rem;
		line-height: 1.6;
		margin: 0;
	}

	.formulario {
		display: flex;
		flex-direction: column;
		gap: 1.05rem;
		margin-top: 1.8rem;
	}

	.campo {
		display: flex;
		flex-direction: column;
		gap: 0.45rem;
	}

	label {
		color: #e2e8f0;
		font-size: 0.88rem;
		font-weight: 500;
	}

	input {
		width: 100%;
		box-sizing: border-box;
		padding: 0.85rem 0.95rem;
		border: 1px solid rgba(148, 163, 184, 0.22);
		border-radius: 10px;
		outline: none;
		background: #060c17;
		color: #ffffff;
		font-size: 0.94rem;
		transition: border-color 0.2s ease, box-shadow 0.2s ease;
	}

	input::placeholder {
		color: #64748b;
	}

	input:focus {
		border-color: #2589ff;
		box-shadow: 0 0 0 3px rgba(37, 137, 255, 0.18);
	}

	.contenedor-password {
		position: relative;
	}

	.contenedor-password input {
		padding-right: 3rem;
	}

	.btn-mostrar {
		position: absolute;
		right: 0.75rem;
		top: 50%;
		transform: translateY(-50%);
		width: 32px;
		height: 32px;
		border-radius: 7px;
		display: grid;
		place-items: center;
		border: 0;
		background: transparent;
		color: #94a3b8;
		cursor: pointer;
		transition: color 0.2s ease, background-color 0.2s ease;
	}

	.btn-mostrar svg {
		width: 19px;
		height: 19px;
	}

	.btn-mostrar:hover {
		color: #ffffff;
		background: rgba(255, 255, 255, 0.05);
	}

	.btn-enviar {
		margin-top: 0.35rem;
		width: 100%;
		padding: 0.92rem 1.25rem;
		border: 0;
		border-radius: 10px;
		background: #0070f3;
		color: #ffffff;
		font-size: 0.95rem;
		font-weight: 700;
		display: inline-flex;
		align-items: center;
		justify-content: center;
		gap: 0.55rem;
		cursor: pointer;
		box-shadow: 0 10px 24px rgba(0, 112, 243, 0.32);
		transition: transform 0.2s ease, background-color 0.2s ease;
	}

	.btn-enviar svg {
		width: 18px;
		height: 18px;
	}

	.btn-enviar:hover:not(:disabled) {
		background: #1d84ff;
		transform: translateY(-1px);
	}

	.btn-enviar:disabled {
		opacity: 0.65;
		cursor: wait;
	}

	.spinner-btn {
		width: 16px;
		height: 16px;
		border: 2px solid rgba(255, 255, 255, 0.35);
		border-top-color: #ffffff;
		border-radius: 50%;
		animation: girar 0.75s linear infinite;
	}

	.alerta {
		font-size: 0.88rem;
		line-height: 1.5;
		padding: 0.75rem 0.9rem;
		border-radius: 9px;
	}

	.alerta.error {
		color: #fecaca;
		background: rgba(127, 29, 29, 0.45);
		border: 1px solid rgba(248, 113, 113, 0.35);
	}

	.estado-carga {
		display: flex;
		align-items: center;
		justify-content: center;
		gap: 0.75rem;
		padding: 2.5rem 0;
		color: #94a3b8;
	}

	.estado-carga p {
		margin: 0;
		font-size: 0.9rem;
	}

	.spinner {
		width: 19px;
		height: 19px;
		border: 2px solid rgba(148, 163, 184, 0.25);
		border-top-color: #2589ff;
		border-radius: 50%;
		animation: girar 0.8s linear infinite;
	}

	@keyframes girar {
		to {
			transform: rotate(360deg);
		}
	}

	.nota-seguridad {
		display: flex;
		align-items: center;
		justify-content: center;
		gap: 0.5rem;
		margin-top: 1.4rem;
		color: #94a3b8;
		font-size: 0.78rem;
	}

	.nota-seguridad svg {
		width: 17px;
		height: 17px;
		color: #38bdf8;
		flex-shrink: 0;
	}

	.pie-panel {
		margin-top: 1.5rem;
		padding-top: 1.25rem;
		border-top: 1px solid rgba(148, 163, 184, 0.14);
		display: flex;
		justify-content: center;
	}

	.enlace-volver {
		display: inline-flex;
		align-items: center;
		gap: 0.45rem;
		color: #93c5fd;
		text-decoration: none;
		font-size: 0.88rem;
		font-weight: 500;
		transition: color 0.2s ease;
	}

	.enlace-volver svg {
		width: 16px;
		height: 16px;
	}

	.enlace-volver:hover {
		color: #ffffff;
	}

	@media (max-width: 480px) {
		.panel-acceso {
			padding: 1.65rem 1.25rem;
		}
	}
</style>