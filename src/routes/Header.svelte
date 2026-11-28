<script>
	import { onMount } from 'svelte';
	import { resolve } from '$app/paths';
	import { page } from '$app/state';
	import { goto } from '$app/navigation';
	import { supabase } from '#lib/supabase.js';

	let menuAbierto = $state(false);
	let usuario = $state(null);
	let rol = $state(null);
	let cargandoAuth = $state(true);

	const enlaces = [
	{ ruta: '/', etiqueta: 'Inicio' },
	{ ruta: '/servicios', etiqueta: 'Servicios' },
	{ ruta: '/nosotros', etiqueta: 'Nosotros' },
	{ ruta: '/contacto', etiqueta: 'Contacto' },
	{ ruta: '/extranet', etiqueta: 'Extranet' },
	{ ruta: '/intranet', etiqueta: 'Intranet' }
];

	function alternarMenu() {
		menuAbierto = !menuAbierto;
	}

	function cerrarMenu() {
		menuAbierto = false;
	}

	onMount(() => {
		let componenteActivo = true;

		async function actualizarSesion(session) {
			if (!componenteActivo) return;

			if (!session?.user) {
				usuario = null;
				rol = null;
				cargandoAuth = false;
				return;
			}

			usuario = session.user;
			cargandoAuth = true;

			const { data, error } = await supabase
				.from('clientes')
				.select('rol')
				.eq('id', session.user.id)
				.single();

			if (!componenteActivo) return;

			if (error) {
				console.error('Error al consultar el rol:', error);
				rol = null;
			} else {
				rol = data?.rol ?? null;
			}

			cargandoAuth = false;
		}

		// Escuchar los cambios de autenticación.
		const { data: authListener } = supabase.auth.onAuthStateChange(
			(evento, session) => {
				// Ejecutar después del callback para evitar bloquear el proceso
				// interno de autenticación de Supabase.
				Promise.resolve().then(() => actualizarSesion(session));
			}
		);

		// Recuperar la sesión guardada al cargar la página.
		supabase.auth.getSession().then(({ data, error }) => {
			if (error) {
				console.error('Error al recuperar la sesión:', error);
			}

			actualizarSesion(data?.session ?? null);
		});

		return () => {
			componenteActivo = false;
			authListener.subscription.unsubscribe();
		};
	});

	async function cerrarSesion() {
		const { error } = await supabase.auth.signOut();

		if (error) {
			console.error('Error al cerrar sesión:', error);
			return;
		}

		cerrarMenu();
		await goto('/login');
	}
</script>

<header class="barra-superior">
	<div class="contenedor-nav">
		<a href={resolve('/')} class="marca" onclick={cerrarMenu}>
			<span class="marca-icono" aria-hidden="true">
				<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
					<rect x="6" y="2.5" width="12" height="19" rx="2.5" />
					<path d="M10 6h4" />
					<circle cx="12" cy="18" r="1" fill="currentColor" stroke="none" />
				</svg>
			</span>
			<span class="marca-texto">
				Jonathan<span class="acento">GSM</span>
			</span>
		</a>

		<nav class="enlaces-escritorio" aria-label="Navegación principal">
			{#each enlaces as enlace}
				<a
					href={resolve(enlace.ruta)}
					class="enlace-nav"
					class:activo={page.url.pathname === enlace.ruta}
					aria-current={page.url.pathname === enlace.ruta ? 'page' : undefined}
				>
					{enlace.etiqueta}
				</a>
			{/each}
		</nav>

		<div class="acciones-nav">
	{#if cargandoAuth}
		<span class="estado-cargando">Verificando...</span>

	{:else if usuario && rol === 'admin'}
		<a href={resolve('/admin')} class="btn-acceso">
			Panel de administración
		</a>
		<button type="button" class="btn-salir" onclick={cerrarSesion}>
			Cerrar sesión
		</button>

	{:else if usuario && rol === 'cliente'}
		<a href={resolve('/extranet/dashboard')} class="btn-acceso">
			Mis solicitudes
		</a>
		<button type="button" class="btn-salir" onclick={cerrarSesion}>
			Cerrar sesión
		</button>

	{:else if usuario && rol === 'empleado'}
		<a href={resolve('/intranet/dashboard')} class="btn-acceso">
			Panel de empleado
		</a>
		<button type="button" class="btn-salir" onclick={cerrarSesion}>
			Cerrar sesión
		</button>

	{:else if usuario && rol === 'proveedor'}
		<a href={resolve('/extranet')} class="btn-acceso">
			Acceso de proveedor
		</a>
		<button type="button" class="btn-salir" onclick={cerrarSesion}>
			Cerrar sesión
		</button>

	{:else if usuario}
		<span class="estado-cargando">Cuenta sin rol asignado</span>

	{:else}
		<a href={resolve('/login')} class="btn-acceso">
			Iniciar sesión
		</a>
	{/if}

	<button
		type="button"
		class="btn-menu"
		aria-label={menuAbierto ? 'Cerrar menú' : 'Abrir menú'}
		aria-expanded={menuAbierto}
		onclick={alternarMenu}
	>
		{#if menuAbierto}
			<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
				<line x1="18" y1="6" x2="6" y2="18" />
				<line x1="6" y1="6" x2="18" y2="18" />
			</svg>
		{:else}
			<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
				<line x1="3" y1="6" x2="21" y2="6" />
				<line x1="3" y1="12" x2="21" y2="12" />
				<line x1="3" y1="18" x2="21" y2="18" />
			</svg>
		{/if}
	</button>
</div>
	</div>

{#if menuAbierto}
	<div class="panel-movil">
		<nav class="enlaces-movil" aria-label="Navegación móvil">
			{#each enlaces as enlace}
				<a
					href={resolve(enlace.ruta)}
					class="enlace-movil"
					class:activo={page.url.pathname === enlace.ruta}
					aria-current={page.url.pathname === enlace.ruta ? 'page' : undefined}
					onclick={cerrarMenu}
				>
					{enlace.etiqueta}
				</a>
			{/each}

			{#if cargandoAuth}
				<span class="estado-cargando">Verificando sesión...</span>

			{:else if usuario && rol === 'admin'}
				<a href={resolve('/admin')} class="acceso-movil" onclick={cerrarMenu}>
					Panel de administración
				</a>
				<button type="button" class="salir-movil" onclick={cerrarSesion}>
					Cerrar sesión
				</button>

			{:else if usuario && rol === 'cliente'}
				<a href={resolve('/extranet/dashboard')} class="acceso-movil" onclick={cerrarMenu}>
					Mis solicitudes
				</a>
				<button type="button" class="salir-movil" onclick={cerrarSesion}>
					Cerrar sesión
				</button>

			{:else if usuario && rol === 'empleado'}
				<a href={resolve('/intranet/dashboard')} class="acceso-movil" onclick={cerrarMenu}>
					Panel de empleado
				</a>
				<button type="button" class="salir-movil" onclick={cerrarSesion}>
					Cerrar sesión
				</button>

			{:else if usuario && rol === 'proveedor'}
				<a href={resolve('/extranet')} class="acceso-movil" onclick={cerrarMenu}>
					Acceso de proveedor
				</a>
				<button type="button" class="salir-movil" onclick={cerrarSesion}>
					Cerrar sesión
				</button>

			{:else if usuario}
				<span class="estado-cargando">Cuenta sin rol asignado</span>

			{:else}
				<a href={resolve('/login')} class="acceso-movil" onclick={cerrarMenu}>
					Iniciar sesión
				</a>
			{/if}
		</nav>
	</div>
{/if}
</header>

<style>
	.barra-superior {
		position: sticky;
		top: 0;
		z-index: 60;
		background: rgba(5, 8, 17, 0.85);
		backdrop-filter: blur(14px);
		border-bottom: 1px solid rgba(56, 189, 248, 0.14);
	}

	.contenedor-nav {
		max-width: 1220px;
		margin: 0 auto;
		padding: 0.95rem 1.5rem;
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 1.5rem;
	}

	.marca {
		display: inline-flex;
		align-items: center;
		gap: 0.7rem;
		color: #ffffff;
		text-decoration: none;
		font-weight: 800;
		font-size: 1.25rem;
		letter-spacing: -0.02em;
	}

	.marca-icono {
		width: 38px;
		height: 38px;
		border-radius: 10px;
		display: grid;
		place-items: center;
		background: linear-gradient(135deg, #0070f3 0%, #0a2463 100%);
		border: 1px solid rgba(56, 189, 248, 0.45);
		color: #ffffff;
		box-shadow: 0 6px 20px rgba(0, 112, 243, 0.28);
	}

	.marca-icono svg {
		width: 20px;
		height: 20px;
	}

	.acento {
		color: #2589ff;
	}

	.enlaces-escritorio {
		display: flex;
		align-items: center;
		gap: 0.35rem;
		padding: 0.3rem;
		border-radius: 999px;
		background: #0b1324;
		border: 1px solid rgba(148, 163, 184, 0.14);
	}

	.enlace-nav {
		color: #cbd5e1;
		text-decoration: none;
		font-size: 0.9rem;
		font-weight: 500;
		padding: 0.5rem 1.05rem;
		border-radius: 999px;
		transition: color 0.2s ease, background-color 0.2s ease;
	}

	.enlace-nav:hover {
		color: #ffffff;
		background: rgba(37, 137, 255, 0.12);
	}

	.enlace-nav.activo {
		color: #ffffff;
		background: #0070f3;
		box-shadow: 0 4px 14px rgba(0, 112, 243, 0.38);
	}

	.acciones-nav {
		display: flex;
		align-items: center;
		gap: 0.75rem;
	}

	.btn-acceso {
		display: inline-flex;
		align-items: center;
		gap: 0.5rem;
		padding: 0.6rem 1.15rem;
		border-radius: 9px;
		background: #0d1b33;
		border: 1px solid rgba(37, 137, 255, 0.45);
		color: #ffffff;
		text-decoration: none;
		font-size: 0.88rem;
		font-weight: 600;
		transition: transform 0.2s ease, background-color 0.2s ease, border-color 0.2s ease;
	}

	.btn-acceso svg {
		width: 16px;
		height: 16px;
		color: #38bdf8;
	}

	.btn-acceso:hover,
	.btn-acceso.activo {
		background: #0070f3;
		border-color: #2589ff;
		transform: translateY(-1px);
	}

	.btn-acceso:hover svg,
	.btn-acceso.activo svg {
		color: #ffffff;
	}

	.btn-menu {
		display: none;
		width: 42px;
		height: 42px;
		border-radius: 9px;
		background: #0b1324;
		border: 1px solid rgba(148, 163, 184, 0.2);
		color: #ffffff;
		align-items: center;
		justify-content: center;
		cursor: pointer;
	}

	.btn-menu svg {
		width: 20px;
		height: 20px;
	}

	.panel-movil {
		background: #070c18;
		border-top: 1px solid rgba(148, 163, 184, 0.12);
		padding: 1rem 1.5rem 1.5rem;
	}

	.enlaces-movil {
		display: flex;
		flex-direction: column;
		gap: 0.5rem;
	}

	.enlace-movil {
		color: #cbd5e1;
		text-decoration: none;
		padding: 0.75rem 0.9rem;
		border-radius: 8px;
		font-weight: 500;
	}

	.enlace-movil:hover,
	.enlace-movil.activo {
		background: rgba(0, 112, 243, 0.16);
		color: #ffffff;
	}

	.acceso-movil {
		margin-top: 0.5rem;
		display: inline-flex;
		align-items: center;
		justify-content: center;
		gap: 0.45rem;
		padding: 0.85rem 1rem;
		border-radius: 9px;
		background: #0070f3;
		color: #ffffff;
		text-decoration: none;
		font-weight: 600;
	}

	.acceso-movil svg {
		width: 16px;
		height: 16px;
	}

	@media (max-width: 860px) {
		.enlaces-escritorio,
		.btn-acceso {
			display: none;
		}

		.btn-menu {
			display: inline-flex;
		}
	}
	.btn-salir {
	padding: 0.6rem 1rem;
	border-radius: 9px;
	background: transparent;
	border: 1px solid rgba(148, 163, 184, 0.3);
	color: #cbd5e1;
	font-size: 0.88rem;
	font-weight: 600;
	cursor: pointer;
	transition: 0.2s ease;
}

.btn-salir:hover {
	background: rgba(239, 68, 68, 0.12);
	border-color: rgba(239, 68, 68, 0.5);
	color: #ffffff;
}

.estado-cargando {
	color: #94a3b8;
	font-size: 0.85rem;
}

.salir-movil {
	width: 100%;
	padding: 0.85rem 1rem;
	border-radius: 9px;
	background: transparent;
	border: 1px solid rgba(148, 163, 184, 0.25);
	color: #cbd5e1;
	font-weight: 600;
	cursor: pointer;
}
</style>