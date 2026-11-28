<script>
	import { resolve } from '$app/paths';
	import { supabase } from '#lib/supabase.js';

	let modo = $state('login');
	let nombre = $state('');
	let telefono = $state('');
	let email = $state('');
	let password = $state('');
	let cargando = $state(false);
	let mensaje = $state('');
	let error = $state('');

	async function enviarFormulario(event) {
		event.preventDefault();

		mensaje = '';
		error = '';
		cargando = true;

		try {
			if (modo === 'registro') {
				const { data, error: registroError } = await supabase.auth.signUp({
					email,
					password,
					options: {
						data: {
							nombre,
							telefono
						}
					}
				});

				if (registroError) throw registroError;

				if (data.session) {
					window.location.href = '/solicitudes';
				} else {
					mensaje = 'Cuenta creada. Revisa tu correo para confirmar el registro.';
				}
			} else {
				const { data, error: loginError } = await supabase.auth.signInWithPassword({
					email,
					password
				});

				if (loginError) throw loginError;

				const { data: perfil, error: perfilError } = await supabase
					.from('clientes')
					.select('rol')
					.eq('id', data.user.id)
					.single();

				if (perfilError) throw perfilError;

				if (perfil.rol === 'admin') {
					window.location.href = '/admin';
				} else {
					window.location.href = '/solicitudes';
				}
			}
		} catch (e) {
			error = e.message || 'Ocurrió un error. Inténtalo nuevamente.';
		} finally {
			cargando = false;
		}
	}
</script>

<svelte:head>
	<title>Acceso de clientes | JonathanGSM</title>
	<meta name="description" content="Accede a tu cuenta o regístrate en JonathanGSM." />
</svelte:head>

<section class="acceso-seccion">
	<div class="contenedor-acceso">
		<div class="panel-acceso">
			<div class="cabecera-acceso">
				<span class="insignia-acceso" aria-hidden="true">
					<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
						<rect x="3" y="11" width="18" height="11" rx="2" ry="2" />
						<path d="M7 11V7a5 5 0 0 1 10 0v4" />
					</svg>
				</span>
				<span class="kicker">ÁREA DE CLIENTES</span>
				<h1>{modo === 'login' ? 'Bienvenido de nuevo' : 'Crea tu cuenta'}</h1>
				<p class="subtitulo">
					{modo === 'login'
						? 'Inicia sesión para gestionar tus solicitudes y servicios.'
						: 'Regístrate para solicitar nuestros servicios técnicos y documentales.'}
				</p>
			</div>

			<div class="pestanas" role="tablist" aria-label="Modo de acceso">
				<button
					type="button"
					role="tab"
					aria-selected={modo === 'login'}
					class:activo={modo === 'login'}
					onclick={() => {
						modo = 'login';
						mensaje = '';
						error = '';
					}}
				>
					Iniciar sesión
				</button>

				<button
					type="button"
					role="tab"
					aria-selected={modo === 'registro'}
					class:activo={modo === 'registro'}
					onclick={() => {
						modo = 'registro';
						mensaje = '';
						error = '';
					}}
				>
					Registrarme
				</button>
			</div>

			<form onsubmit={enviarFormulario} class="formulario">
				{#if modo === 'registro'}
					<div class="campo">
						<label for="nombre">Nombre completo</label>
						<input
							id="nombre"
							type="text"
							bind:value={nombre}
							placeholder="Tu nombre completo"
							required
						/>
					</div>

					<div class="campo">
						<label for="telefono">Teléfono</label>
						<input
							id="telefono"
							type="tel"
							bind:value={telefono}
							placeholder="Ej. 829-323-5909"
							required
						/>
					</div>
				{/if}

				<div class="campo">
					<label for="email">Correo electrónico</label>
					<input
						id="email"
						type="email"
						bind:value={email}
						placeholder="correo@ejemplo.com"
						autocomplete="email"
						required
					/>
				</div>

				<div class="campo">
					<label for="password">Contraseña</label>
					<input
						id="password"
						type="password"
						bind:value={password}
						placeholder="Mínimo 6 caracteres"
						autocomplete={modo === 'login' ? 'current-password' : 'new-password'}
						minlength="6"
						required
					/>
				</div>

				{#if error}
					<div class="alerta error" role="alert">{error}</div>
				{/if}

				{#if mensaje}
					<div class="alerta mensaje" role="status">{mensaje}</div>
				{/if}

				<button class="btn-enviar" type="submit" disabled={cargando}>
					{#if cargando}
						<span>Procesando...</span>
					{:else if modo === 'login'}
						<span>Entrar a mi cuenta</span>
						<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
							<line x1="5" y1="12" x2="19" y2="12" />
							<polyline points="12 5 19 12 12 19" />
						</svg>
					{:else}
						<span>Crear cuenta</span>
						<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
							<line x1="5" y1="12" x2="19" y2="12" />
							<polyline points="12 5 19 12 12 19" />
						</svg>
					{/if}
				</button>
			</form>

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
		padding: 3.5rem 0 4.5rem;
		background: radial-gradient(circle at 50% 10%, rgba(0, 112, 243, 0.16), transparent 55%);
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

	.subtitulo {
		color: #94a3b8;
		font-size: 0.94rem;
		line-height: 1.6;
		margin: 0;
	}

	.pestanas {
		display: grid;
		grid-template-columns: 1fr 1fr;
		gap: 0.4rem;
		margin: 1.65rem 0 1.4rem;
		padding: 0.3rem;
		background: #060b14;
		border: 1px solid rgba(148, 163, 184, 0.14);
		border-radius: 11px;
	}

	.pestanas button {
		border: 0;
		border-radius: 8px;
		padding: 0.68rem 0.75rem;
		background: transparent;
		color: #94a3b8;
		font-size: 0.9rem;
		font-weight: 600;
		cursor: pointer;
		transition: background-color 0.2s ease, color 0.2s ease;
	}

	.pestanas button:hover {
		color: #ffffff;
	}

	.pestanas button.activo {
		background: #0070f3;
		color: #ffffff;
		box-shadow: 0 4px 12px rgba(0, 112, 243, 0.35);
	}

	.formulario {
		display: flex;
		flex-direction: column;
		gap: 1.05rem;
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

	.alerta.mensaje {
		color: #bbf7d0;
		background: rgba(20, 83, 45, 0.45);
		border: 1px solid rgba(74, 222, 128, 0.35);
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