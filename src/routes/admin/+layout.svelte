
<script>
	import { onMount } from 'svelte';
	import { page } from '$app/state';
	import { goto } from '$app/navigation';
	import { supabase } from '#lib/supabase.js';

	let { children } = $props();

	let verificando = $state(true);
	let errorVerificacion = $state('');
	let menuAbierto = $state(false);

	let usuarioAutorizado = false;

	const menu = [
		{ nombre: 'Resumen', ruta: '/admin', icono: 'resumen' },
		{ nombre: 'Clientes', ruta: '/admin/clientes', icono: 'clientes' },
		{ nombre: 'Solicitudes', ruta: '/admin/solicitudes', icono: 'solicitudes' },
		{ nombre: 'Productos', ruta: '/admin/productos', icono: 'productos' },
		{ nombre: 'Configuración', ruta: '/admin/configuracion', icono: 'configuracion' }
	];

	function alternarMenu() {
		menuAbierto = !menuAbierto;
	}

	function cerrarMenu() {
		menuAbierto = false;
	}

	async function verificarAdministrador() {
		verificando = true;
		errorVerificacion = '';
		usuarioAutorizado = false;

		try {
			const {
				data: { user },
				error: errorUsuario
			} = await supabase.auth.getUser();

			if (errorUsuario || !user) {
				await goto('/login');
				return;
			}

			const { data: perfil, error: errorPerfil } = await supabase
				.from('clientes')
				.select('rol')
				.eq('id', user.id)
				.single();

			if (errorPerfil || !perfil) {
				errorVerificacion =
					'No se pudo verificar tu cuenta. Comprueba tu conexión e inténtalo nuevamente.';
				return;
			}

			if (perfil.rol !== 'admin') {
				await goto('/solicitudes');
				return;
			}

			usuarioAutorizado = true;
		} catch (error) {
			console.error('Error verificando administrador:', error);
			errorVerificacion = 'Ocurrió un error al verificar el acceso.';
		} finally {
			verificando = false;
		}
	}

	onMount(() => {
		verificarAdministrador();

		// Detectar cuando la sesión se cierra o cambia.
		const {
			data: { subscription }
		} = supabase.auth.onAuthStateChange((evento) => {
			if (evento === 'SIGNED_OUT') {
				usuarioAutorizado = false;
				goto('/login');
			}
		});

		return () => {
			subscription.unsubscribe();
		};
	});
</script>

<svelte:head>
	<title>Panel Administrativo | JonathanGSM</title>
	<meta
		name="description"
		content="Panel administrativo de JonathanGSM."
	/>
</svelte:head>

<div class="admin-shell">
	{#if verificando}
		<div class="estado-pantalla">
			<div class="tarjeta-estado">
				<span class="indicador-carga" aria-hidden="true"></span>
				<p>Verificando acceso administrativo...</p>
			</div>
		</div>

	{:else if errorVerificacion}
		<div class="estado-pantalla">
			<div class="tarjeta-estado error">
				<p>{errorVerificacion}</p>

				<button
					type="button"
					class="btn-accion"
					onclick={verificarAdministrador}
				>
					Volver a intentar
				</button>

				<button
					type="button"
					class="btn-secundario"
					onclick={() => goto('/login')}
				>
					Ir a iniciar sesión
				</button>
			</div>
		</div>

	{:else if usuarioAutorizado}
		<div class="admin-layout">
			<aside class="sidebar" class:abierto={menuAbierto}>
				<div class="sidebar-top">
					<a
						href="/admin"
						class="marca-admin"
						onclick={cerrarMenu}
					>
						<span class="badge-admin" aria-hidden="true">JG</span>

						<div>
							<span class="titulo-admin">
								Jonathan<span class="acento">GSM</span>
							</span>
							<small class="subtitulo-admin">Panel Admin</small>
						</div>
					</a>

					<button
						type="button"
						class="btn-cerrar-movil"
						aria-label="Cerrar menú lateral"
						onclick={cerrarMenu}
					>
						<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
							<line x1="18" y1="6" x2="6" y2="18" />
							<line x1="6" y1="6" x2="18" y2="18" />
						</svg>
					</button>
				</div>

				<nav class="menu-admin" aria-label="Secciones administrativas">
					{#each menu as item}
						<a
							href={item.ruta}
							class="item-menu"
							class:activo={page.url.pathname === item.ruta}
							aria-current={page.url.pathname === item.ruta ? 'page' : undefined}
							onclick={cerrarMenu}
						>
							<span class="icono-menu" aria-hidden="true">
								{#if item.icono === 'resumen'}
									<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
										<rect x="3" y="3" width="7" height="9" rx="1" />
										<rect x="14" y="3" width="7" height="5" rx="1" />
										<rect x="14" y="12" width="7" height="9" rx="1" />
										<rect x="3" y="16" width="7" height="5" rx="1" />
									</svg>
								{:else if item.icono === 'clientes'}
									<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
										<path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2" />
										<circle cx="9" cy="7" r="4" />
										<path d="M23 21v-2a4 4 0 0 0-3-3.87" />
										<path d="M16 3.13a4 4 0 0 1 0 7.75" />
									</svg>
								{:else if item.icono === 'solicitudes'}
									<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
										<path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z" />
										<polyline points="14 2 14 8 20 8" />
										<line x1="8" y1="13" x2="16" y2="13" />
										<line x1="8" y1="17" x2="13" y2="17" />
									</svg>
								{:else if item.icono === 'productos'}
									<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
										<path d="M21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73l7 4a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16z" />
										<polyline points="3.27 6.96 12 12.01 20.73 6.96" />
										<line x1="12" y1="22.08" x2="12" y2="12" />
									</svg>
								{:else}
									<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
										<circle cx="12" cy="12" r="3" />
										<path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 0 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-4 0v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 0 1-2.83-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1 0-4h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 0 1 2.83-2.83l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 4 0v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 0 1 2.83 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 0 4h-.09a1.65 1.65 0 0 0-1.51 1z" />
									</svg>
								{/if}
							</span>

							<span>{item.nombre}</span>
						</a>
					{/each}
				</nav>

				<div class="sidebar-footer">
					<a
						href="/"
						class="enlace-publico"
						onclick={cerrarMenu}
					>
						<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
							<line x1="19" y1="12" x2="5" y2="12" />
							<polyline points="12 19 5 12 12 5" />
						</svg>
						<span>Ver sitio público</span>
					</a>
				</div>
			</aside>

			<div class="admin-contenido">
				<header class="topbar-admin">
					<button
						type="button"
						class="btn-abrir-movil"
						aria-label="Abrir menú lateral"
						aria-expanded={menuAbierto}
						onclick={alternarMenu}
					>
						<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
							<line x1="3" y1="6" x2="21" y2="6" />
							<line x1="3" y1="12" x2="21" y2="12" />
							<line x1="3" y1="18" x2="21" y2="18" />
						</svg>
					</button>

					<span class="etiqueta-rol">
						ADMINISTRACIÓN • VILLA SOMBRERO, BANÍ
					</span>
				</header>

				<main class="admin-main">
					{@render children()}
				</main>
			</div>
		</div>
	{/if}
</div>

<style>
	:global(*) {
		box-sizing: border-box;
	}

	:global(body) {
		margin: 0;
		background: #050811;
		color: #f8fafc;
	}

	.admin-shell {
		min-height: 100vh;
		width: 100%;
		background: #050811;
		color: #f8fafc;
	}

	.estado-pantalla {
		min-height: 75vh;
		display: grid;
		place-items: center;
		padding: 1.5rem;
	}

	.tarjeta-estado {
		background: #0b1220;
		border: 1px solid rgba(37, 137, 255, 0.3);
		border-radius: 16px;
		padding: 2rem;
		text-align: center;
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 1rem;
		max-width: 380px;
		width: 100%;
	}

	.tarjeta-estado.error {
		border-color: rgba(248, 113, 113, 0.4);
	}

	.tarjeta-estado p {
		color: #cbd5e1;
		margin: 0;
	}

	.indicador-carga {
		width: 28px;
		height: 28px;
		border-radius: 50%;
		border: 3px solid rgba(56, 189, 248, 0.22);
		border-top-color: #2589ff;
		animation: girar 0.8s linear infinite;
	}

	@keyframes girar {
		to {
			transform: rotate(360deg);
		}
	}

	.btn-accion,
	.btn-secundario {
		padding: 0.7rem 1.2rem;
		border-radius: 9px;
		border: 0;
		font-weight: 600;
		cursor: pointer;
	}

	.btn-accion {
		background: #0070f3;
		color: #ffffff;
	}

	.btn-secundario {
		background: #172338;
		color: #cbd5e1;
	}

	.admin-layout {
		display: grid;
		grid-template-columns: 255px 1fr;
		min-height: 100vh;
	}

	.sidebar {
		background: #080e1c;
		border-right: 1px solid rgba(148, 163, 184, 0.14);
		padding: 1.5rem 1rem;
		display: flex;
		flex-direction: column;
		gap: 1.5rem;
	}

	.sidebar-top {
		display: flex;
		align-items: center;
		justify-content: space-between;
		padding: 0 0.5rem;
	}

	.marca-admin {
		display: flex;
		align-items: center;
		gap: 0.75rem;
		text-decoration: none;
		color: #ffffff;
	}

	.badge-admin {
		width: 38px;
		height: 38px;
		border-radius: 10px;
		display: grid;
		place-items: center;
		background: linear-gradient(135deg, #0070f3 0%, #0a2463 100%);
		border: 1px solid rgba(56, 189, 248, 0.4);
		font-weight: 800;
		font-size: 0.92rem;
	}

	.titulo-admin {
		display: block;
		font-weight: 800;
		font-size: 1.05rem;
		line-height: 1.15;
	}

	.acento {
		color: #2589ff;
	}

	.subtitulo-admin {
		display: block;
		color: #94a3b8;
		font-size: 0.75rem;
	}

	.btn-cerrar-movil,
	.btn-abrir-movil {
		display: none;
		width: 38px;
		height: 38px;
		border-radius: 8px;
		background: #0d172a;
		border: 1px solid rgba(148, 163, 184, 0.2);
		color: #ffffff;
		align-items: center;
		justify-content: center;
		cursor: pointer;
	}

	.btn-cerrar-movil svg,
	.btn-abrir-movil svg {
		width: 18px;
		height: 18px;
	}

	.menu-admin {
		display: flex;
		flex-direction: column;
		gap: 0.35rem;
		flex: 1;
	}

	.item-menu {
		display: flex;
		align-items: center;
		gap: 0.75rem;
		padding: 0.75rem 0.9rem;
		border-radius: 10px;
		text-decoration: none;
		color: #cbd5e1;
		font-size: 0.92rem;
		font-weight: 500;
		transition: background-color 0.2s ease, color 0.2s ease;
	}

	.item-menu:hover {
		background: rgba(37, 137, 255, 0.12);
		color: #ffffff;
	}

	.item-menu.activo {
		background: #0070f3;
		color: #ffffff;
		font-weight: 600;
		box-shadow: 0 6px 18px rgba(0, 112, 243, 0.32);
	}

	.icono-menu {
		width: 18px;
		height: 18px;
		display: inline-flex;
		align-items: center;
		justify-content: center;
		flex-shrink: 0;
	}

	.icono-menu svg {
		width: 18px;
		height: 18px;
	}

	.sidebar-footer {
		border-top: 1px solid rgba(148, 163, 184, 0.14);
		padding-top: 1rem;
	}

	.enlace-publico {
		display: flex;
		align-items: center;
		gap: 0.55rem;
		padding: 0.65rem 0.85rem;
		border-radius: 9px;
		text-decoration: none;
		color: #93c5fd;
		font-size: 0.88rem;
		font-weight: 500;
	}

	.enlace-publico svg {
		width: 16px;
		height: 16px;
	}

	.enlace-publico:hover {
		color: #ffffff;
		background: rgba(255, 255, 255, 0.04);
	}

	.admin-contenido {
		display: flex;
		flex-direction: column;
		min-width: 0;
	}

	.topbar-admin {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 1rem;
		padding: 0.9rem 1.75rem;
		background: #070c18;
		border-bottom: 1px solid rgba(148, 163, 184, 0.12);
	}

	.etiqueta-rol {
		font-size: 0.74rem;
		font-weight: 700;
		letter-spacing: 0.12em;
		color: #38bdf8;
	}

	.admin-main {
		padding: 1.75rem;
		flex: 1;
		min-width: 0;
	}

	@media (max-width: 900px) {
		.admin-layout {
			grid-template-columns: 1fr;
		}

		.sidebar {
			display: none;
			position: fixed;
			inset: 0 auto 0 0;
			width: 260px;
			height: 100vh;
			overflow-y: auto;
			z-index: 80;
		}

		.sidebar.abierto {
			display: flex;
		}

		.btn-cerrar-movil,
		.btn-abrir-movil {
			display: inline-flex;
		}

		.topbar-admin {
			padding: 0.9rem 1rem;
		}
	}

	@media (max-width: 600px) {
		.admin-main {
			padding: 1rem;
		}

		.etiqueta-rol {
			font-size: 0.65rem;
			letter-spacing: 0.06em;
		}
	}
</style>