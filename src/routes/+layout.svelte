
<script>
	import { resolve } from '$app/paths';
	import { page } from '$app/state';
	import './layout.css';
	import Header from './Header.svelte';

	let { children } = $props();

let esAdmin = $derived(page.url.pathname.startsWith('/admin'));

let esDashboardPrivado = $derived(
	esAdmin ||
		page.url.pathname.startsWith('/intranet/dashboard') ||
		page.url.pathname.startsWith('/extranet/dashboard')
);
</script>

<svelte:head>
	<link rel="preconnect" href="https://fonts.googleapis.com" />
	<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
	<link
		href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Plus+Jakarta+Sans:wght@600;700;800;900&display=swap"
		rel="stylesheet"
	/>
</svelte:head>

<div class="app">
	{#if !esDashboardPrivado}
		<Header />
	{/if}

	<main>
		{@render children()}
	</main>

	{#if !esDashboardPrivado}
		<footer class="pie-sitio">
			<div class="contenedor-pie">
				<div class="marca-pie">
					<span class="nombre-pie">Jonathan<span class="acento-pie">GSM</span></span>
					<p>Reparación de celulares, microsoldadura y soluciones documentales en Villa Sombrero, Baní.</p>
				</div>

			<nav class="enlaces-pie" aria-label="Enlaces del pie de página">
	<a href={resolve('/')}>Inicio</a>
	<a href={resolve('/servicios')}>Servicios</a>
	<a href={resolve('/nosotros')}>Nosotros</a>
	<a href={resolve('/contacto')}>Contacto</a>
	<a href={resolve('/extranet')}>Extranet</a>
	<a href={resolve('/intranet')}>Intranet</a>
	<a href={resolve('/login')}>Clientes</a>
</nav>

				<div class="datos-pie">
					<span>WhatsApp: 829-323-5909</span>
					<span>© 2026 JonathanGSM • Villa Sombrero, Baní, RD</span>
				</div>
			</div>
		</footer>
	{/if}
</div>

<style>
	.app {
		display: flex;
		flex-direction: column;
		min-height: 100vh;
		width: 100%;
		background-color: #050811;
		color: #f8fafc;
		font-family: 'Inter', system-ui, -apple-system, sans-serif;
	}

	main {
		flex: 1;
		width: 100%;
		min-width: 0;
	}

	.pie-sitio {
		background-color: #04070f;
		border-top: 1px solid rgba(148, 163, 184, 0.14);
		padding: 2.25rem 0;
		width: 100%;
	}

	.contenedor-pie {
		max-width: 1220px;
		margin: 0 auto;
		padding: 0 1.5rem;
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 2rem;
		flex-wrap: wrap;
	}

	.nombre-pie {
		font-family: 'Plus Jakarta Sans', 'Inter', system-ui, sans-serif;
		font-weight: 800;
		font-size: 1.15rem;
		color: #ffffff;
		letter-spacing: -0.02em;
	}

	.acento-pie {
		color: #2589ff;
	}

	.marca-pie p {
		margin: 0.35rem 0 0;
		color: #94a3b8;
		font-size: 0.86rem;
		max-width: 390px;
		line-height: 1.5;
	}

	.enlaces-pie {
		display: flex;
		flex-wrap: wrap;
		gap: 1.25rem;
	}

	.enlaces-pie a {
		color: #cbd5e1;
		text-decoration: none;
		font-size: 0.88rem;
		font-weight: 500;
		transition: color 0.2s ease;
	}

	.enlaces-pie a:hover {
		color: #38bdf8;
	}

	.datos-pie {
		display: flex;
		flex-direction: column;
		align-items: flex-end;
		gap: 0.25rem;
		color: #94a3b8;
		font-size: 0.84rem;
	}

	@media (max-width: 820px) {
		.contenedor-pie {
			flex-direction: column;
			align-items: flex-start;
		}

		.datos-pie {
			align-items: flex-start;
		}
	}
</style>