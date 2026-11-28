<script>
	import { onMount } from 'svelte';
	import { goto } from '$app/navigation';
	import { supabase } from '#lib/supabase.js';

	let { children } = $props();

	let verificando = $state(true);
	let nombreEmpleado = $state('');
	let emailEmpleado = $state('');

	onMount(() => {
		let activo = true;

		const { data: { subscription } } = supabase.auth.onAuthStateChange(
			(evento, session) => {
				if (evento === 'SIGNED_OUT' || !session) {
					goto('/intranet', { replaceState: true });
				}
			}
		);

		async function verificarEmpleado() {
			try {
				const { data: { user }, error: errorUsuario } =
					await supabase.auth.getUser();

				if (errorUsuario || !user) {
					await goto('/intranet', { replaceState: true });
					return;
				}

				const { data: perfil, error: errorPerfil } = await supabase
					.from('clientes')
					.select('nombre, email, rol')
					.eq('id', user.id)
					.single();

				if (errorPerfil || !perfil) {
					await goto('/intranet', { replaceState: true });
					return;
				}

				if (perfil.rol !== 'empleado') {
					const destinos = {
						admin: '/admin',
						cliente: '/solicitudes',
						proveedor: '/extranet/dashboard'
					};

					await goto(destinos[perfil.rol] || '/intranet', {
						replaceState: true
					});
					return;
				}

				if (activo) {
					nombreEmpleado = perfil.nombre || 'Empleado';
					emailEmpleado = perfil.email || user.email || '';
					verificando = false;
				}
			} catch (error) {
				console.error('Error verificando empleado:', error);
				await goto('/intranet', { replaceState: true });
			}
		}

		verificarEmpleado();

		return () => {
			activo = false;
			subscription.unsubscribe();
		};
	});

	async function cerrarSesion() {
		const { error } = await supabase.auth.signOut();

		if (error) {
			console.error('Error al cerrar sesión:', error.message);
			return;
		}

		await goto('/intranet', { replaceState: true });
	}
</script>

<svelte:head>
	<title>Intranet | JonathanGSM</title>
	<meta
		name="description"
		content="Panel interno de empleados de JonathanGSM."
	/>
</svelte:head>

{#if verificando}
	<div class="pantalla-carga">
		<div class="tarjeta-carga">
			<div class="loader" aria-hidden="true"></div>
			<span class="kicker-carga">JONATHANGSM • INTRANET</span>
			<p>Verificando acceso...</p>
		</div>
	</div>
{:else}
	<div class="intranet">
		<header class="barra-superior">
			<a href="/intranet/dashboard" class="marca">
				<span class="marca-icono" aria-hidden="true">
					<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
						<rect x="6" y="2.5" width="12" height="19" rx="2.5" />
						<line x1="12" y1="18" x2="12.01" y2="18" />
					</svg>
				</span>
				<span class="marca-texto">
					<strong>Jonathan<span class="acento">GSM</span></strong>
					<small>INTRANET</small>
				</span>
			</a>

			<div class="perfil">
				<div class="datos">
					<strong>{nombreEmpleado}</strong>
					<small>{emailEmpleado}</small>
				</div>

				<div class="avatar" aria-hidden="true">
					{nombreEmpleado.charAt(0).toUpperCase()}
				</div>

				<button type="button" class="btn-salir" onclick={cerrarSesion}>
					<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
						<path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4" />
						<polyline points="16 17 21 12 16 7" />
						<line x1="21" y1="12" x2="9" y2="12" />
					</svg>
					<span>Cerrar sesión</span>
				</button>
			</div>
		</header>

		<main class="contenido">
			{@render children()}
		</main>

		<footer class="pie-intranet">
			<div class="contenedor-pie">
				<span>Jonathan<strong class="acento">GSM</strong></span>
				<span>Panel interno de empleados • Villa Sombrero, Baní</span>
			</div>
		</footer>
	</div>
{/if}

<style>
	:global(body) {
		margin: 0;
		background: #050811;
		color: #f8fafc;
	}

	.intranet {
		min-height: 100vh;
		display: flex;
		flex-direction: column;
		background: radial-gradient(circle at 80% 0%, rgba(0, 112, 243, 0.14), transparent 45%), #050811;
		color: #f8fafc;
		font-family: 'Inter', system-ui, -apple-system, sans-serif;
	}

	.barra-superior {
		min-height: 76px;
		padding: 0.85rem 5%;
		background: rgba(8, 14, 28, 0.92);
		backdrop-filter: blur(14px);
		color: #ffffff;
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 20px;
		border-bottom: 1px solid rgba(56, 189, 248, 0.16);
	}

	.marca {
		display: inline-flex;
		align-items: center;
		gap: 12px;
		color: #ffffff;
		text-decoration: none;
	}

	.marca-icono {
		width: 40px;
		height: 40px;
		border-radius: 11px;
		background: linear-gradient(135deg, #0070f3 0%, #0a2463 100%);
		border: 1px solid rgba(56, 189, 248, 0.42);
		display: grid;
		place-items: center;
		color: #ffffff;
		box-shadow: 0 6px 18px rgba(0, 112, 243, 0.28);
	}

	.marca-icono svg {
		width: 20px;
		height: 20px;
	}

	.acento {
		color: #2589ff;
	}

	.marca-texto strong,
	.marca-texto small {
		display: block;
	}

	.marca-texto strong {
		font-size: 16px;
		font-weight: 800;
		letter-spacing: -0.02em;
	}

	.marca-texto small {
		margin-top: 3px;
		color: #38bdf8;
		font-size: 10px;
		font-weight: 700;
		letter-spacing: 2px;
	}

	.perfil {
		display: flex;
		align-items: center;
		gap: 14px;
	}

	.datos {
		text-align: right;
	}

	.datos strong,
	.datos small {
		display: block;
	}

	.datos strong {
		font-size: 13px;
		font-weight: 600;
		color: #f8fafc;
	}

	.datos small {
		margin-top: 3px;
		color: #94a3b8;
		font-size: 11.5px;
	}

	.avatar {
		width: 38px;
		height: 38px;
		border-radius: 50%;
		display: grid;
		place-items: center;
		background: rgba(0, 112, 243, 0.16);
		border: 1px solid rgba(56, 189, 248, 0.38);
		color: #38bdf8;
		font-weight: 700;
		font-size: 14px;
		flex-shrink: 0;
	}

	.btn-salir {
		display: inline-flex;
		align-items: center;
		gap: 7px;
		padding: 9px 14px;
		border: 1px solid rgba(148, 163, 184, 0.24);
		border-radius: 9px;
		background: #0d172a;
		color: #f8fafc;
		cursor: pointer;
		font-size: 12.5px;
		font-weight: 600;
		transition: background-color 0.2s ease, border-color 0.2s ease, transform 0.2s ease;
	}

	.btn-salir svg {
		width: 15px;
		height: 15px;
		color: #38bdf8;
	}

	.btn-salir:hover {
		background: #0070f3;
		border-color: #2589ff;
		transform: translateY(-1px);
	}

	.btn-salir:hover svg {
		color: #ffffff;
	}

	.contenido {
		width: min(1220px, 92%);
		margin: 0 auto;
		padding: 36px 0 60px;
		flex: 1;
		min-width: 0;
	}

	.pie-intranet {
		padding: 20px 5%;
		background: #04070f;
		border-top: 1px solid rgba(148, 163, 184, 0.14);
		color: #94a3b8;
		font-size: 12px;
	}

	.contenedor-pie {
		max-width: 1220px;
		margin: 0 auto;
		display: flex;
		justify-content: space-between;
		align-items: center;
		gap: 12px;
	}

	.pantalla-carga {
		min-height: 100vh;
		display: flex;
		justify-content: center;
		align-items: center;
		padding: 24px;
		background: #050811;
		color: #cbd5e1;
		font-family: 'Inter', system-ui, -apple-system, sans-serif;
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
		letter-spacing: 2px;
	}

	.tarjeta-carga p {
		margin: 0;
		font-size: 14px;
		color: #e2e8f0;
	}

	.loader {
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

	@media (max-width: 650px) {
		.barra-superior {
			padding: 14px 5%;
			align-items: flex-start;
			flex-direction: column;
		}

		.perfil {
			width: 100%;
			justify-content: space-between;
			flex-wrap: wrap;
		}

		.datos {
			text-align: left;
			flex: 1;
		}

		.contenedor-pie {
			gap: 8px;
			flex-direction: column;
			align-items: flex-start;
		}
	}
</style>