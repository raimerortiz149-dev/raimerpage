<script>
	import { resolve } from '$app/paths';

	const whatsappUrl =
		'https://wa.me/18293235909?text=' +
		encodeURIComponent('Hola JonathanGSM, me gustaría solicitar información sobre sus servicios.');

	const accesosRapidos = [
		{
			titulo: 'Reparación y Microsoldadura',
			detalle: 'Diagnóstico técnico y reparación electrónica de precisión para dispositivos móviles.',
			ruta: '/servicios',
			enlaceTexto: 'Ver servicios técnicos'
		},
		{
			titulo: 'Gestión y Documentación',
			detalle: 'Copias, impresiones, digitación, digitalización, contratos y plastificación.',
			ruta: '/servicios',
			enlaceTexto: 'Ver soluciones documentales'
		},
		{
			titulo: 'Atención Directa y Ubicación',
			detalle: 'Estamos en Villa Sombrero, Baní, listos para atenderte por WhatsApp o en local.',
			ruta: '/contacto',
			enlaceTexto: 'Ir a contacto'
		}
	];
</script>

<svelte:head>
	<title>JonathanGSM | Inicio — Villa Sombrero, Baní</title>
	<meta
		name="description"
		content="Reparación de celulares, microsoldadura y servicios de papelería y documentos en Villa Sombrero, Baní, República Dominicana."
	/>
</svelte:head>

<section class="hero">
	<div class="contenedor hero-grid">
		<div class="hero-contenido">
			<div class="insignia">
				<span class="punto-activo" aria-hidden="true"></span>
				<span>Villa Sombrero, Baní • República Dominicana</span>
			</div>

			<h1>
				Soluciones técnicas y documentales con <span class="acento-azul">precisión profesional</span>.
			</h1>

			<p class="hero-descripcion">
				En <strong>JonathanGSM</strong> brindamos reparación de celulares, microsoldadura electrónica,
				impresiones, digitación, contratos y papelería bajo un estándar de orden, confianza y
				atención cercana.
			</p>

			<div class="hero-acciones">
				<a href={resolve('/servicios')} class="btn-primario">
					<span>Explorar servicios</span>
					<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
						<line x1="5" y1="12" x2="19" y2="12" />
						<polyline points="12 5 19 12 12 19" />
					</svg>
				</a>

				<a href={whatsappUrl} target="_blank" rel="noopener noreferrer" class="btn-secundario">
					<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
						<path d="M21 11.5a8.38 8.38 0 0 1-.9 3.8 8.5 8.5 0 0 1-7.6 4.7 8.38 8.38 0 0 1-3.8-.9L3 21l1.9-5.7a8.38 8.38 0 0 1-.9-3.8 8.5 8.5 0 0 1 4.7-7.6 8.38 8.38 0 0 1 3.8-.9h.5a8.48 8.48 0 0 1 8 8v.5z" />
					</svg>
					<span>WhatsApp 829-323-5909</span>
				</a>
			</div>

			<div class="meta-local">
				<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
					<path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z" />
					<circle cx="12" cy="10" r="3" />
				</svg>
				<span>Villa Sombrero, Baní, Provincia Peravia</span>
			</div>
		</div>

		<div class="hero-panel" aria-label="Resumen operativo de JonathanGSM">
			<div class="tarjeta-sistema">
				<div class="cabecera-sistema">
					<span class="codigo-sistema">JONATHANGSM // OPERACIÓN</span>
					<span class="estado-sistema">Activo</span>
				</div>

				<div class="bloque-sistema">
					<div class="icono-bloque" aria-hidden="true">
						<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
							<rect x="4" y="4" width="16" height="16" rx="2" />
							<rect x="9" y="9" width="6" height="6" />
							<line x1="9" y1="1" x2="9" y2="4" />
							<line x1="15" y1="1" x2="15" y2="4" />
							<line x1="9" y1="20" x2="9" y2="23" />
							<line x1="15" y1="20" x2="15" y2="23" />
						</svg>
					</div>
					<div>
						<h2>Soporte y Microsoldadura</h2>
						<p>Revisión de hardware, software y componentes electrónicos con criterio técnico.</p>
					</div>
				</div>

				<div class="bloque-sistema">
					<div class="icono-bloque" aria-hidden="true">
						<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
							<path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z" />
							<polyline points="14 2 14 8 20 8" />
							<line x1="8" y1="13" x2="16" y2="13" />
							<line x1="8" y1="17" x2="13" y2="17" />
						</svg>
					</div>
					<div>
						<h2>Centro Documental y Papelería</h2>
						<p>Impresiones, copias, digitación, contratos y plastificación con entrega ágil.</p>
					</div>
				</div>

				<div class="pie-sistema">
					<span>6 servicios especializados</span>
					<a href={resolve('/contacto')}>Contactar ahora →</a>
				</div>
			</div>
		</div>
	</div>
</section>

<section class="accesos">
	<div class="contenedor">
		<div class="encabezado-seccion">
			<span class="kicker">ACCESO RÁPIDO</span>
			<h2>¿Qué necesitas resolver hoy?</h2>
			<p>Navega directamente hacia nuestros servicios, conoce nuestro enfoque o comunícate con nosotros.</p>
		</div>

		<div class="grid-accesos">
			{#each accesosRapidos as item}
				<article class="tarjeta-acceso">
					<h3>{item.titulo}</h3>
					<p>{item.detalle}</p>
					<a href={resolve(item.ruta)} class="enlace-tarjeta">
						<span>{item.enlaceTexto}</span>
						<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
							<line x1="5" y1="12" x2="19" y2="12" />
							<polyline points="12 5 19 12 12 19" />
						</svg>
					</a>
				</article>
			{/each}
		</div>
	</div>
</section>

<style>
	.contenedor {
		max-width: 1220px;
		margin: 0 auto;
		padding: 0 1.5rem;
	}

	.hero {
		padding: 4.5rem 0 3.5rem;
		background: radial-gradient(circle at 78% 18%, rgba(0, 112, 243, 0.18), transparent 46%);
	}

	.hero-grid {
		display: grid;
		grid-template-columns: 1.15fr 0.85fr;
		gap: 3rem;
		align-items: center;
	}

	.insignia {
		display: inline-flex;
		align-items: center;
		gap: 0.6rem;
		padding: 0.4rem 0.9rem;
		border-radius: 999px;
		background: #0b1528;
		border: 1px solid rgba(37, 137, 255, 0.35);
		color: #60a5fa;
		font-size: 0.82rem;
		font-weight: 600;
		margin-bottom: 1.4rem;
	}

	.punto-activo {
		width: 8px;
		height: 8px;
		border-radius: 50%;
		background: #2589ff;
		box-shadow: 0 0 10px #2589ff;
	}

	h1 {
		color: #ffffff;
		font-size: clamp(2.2rem, 4.4vw, 3.45rem);
		line-height: 1.12;
		letter-spacing: -0.03em;
		margin: 0 0 1.25rem;
	}

	.acento-azul {
		color: #2589ff;
	}

	.hero-descripcion {
		color: #94a3b8;
		font-size: 1.05rem;
		line-height: 1.75;
		max-width: 580px;
		margin: 0 0 2rem;
	}

	.hero-descripcion strong {
		color: #ffffff;
	}

	.hero-acciones {
		display: flex;
		flex-wrap: wrap;
		gap: 1rem;
		margin-bottom: 2rem;
	}

	.btn-primario,
	.btn-secundario {
		display: inline-flex;
		align-items: center;
		gap: 0.6rem;
		padding: 0.9rem 1.45rem;
		border-radius: 10px;
		text-decoration: none;
		font-weight: 600;
		font-size: 0.94rem;
		transition: transform 0.2s ease, background-color 0.2s ease, border-color 0.2s ease;
	}

	.btn-primario {
		background: #0070f3;
		color: #ffffff;
		box-shadow: 0 10px 24px rgba(0, 112, 243, 0.32);
	}

	.btn-primario:hover {
		background: #1d84ff;
		transform: translateY(-2px);
	}

	.btn-secundario {
		background: #0c1424;
		color: #ffffff;
		border: 1px solid rgba(148, 163, 184, 0.24);
	}

	.btn-secundario:hover {
		background: #122038;
		border-color: #2589ff;
		transform: translateY(-2px);
	}

	.btn-primario svg,
	.btn-secundario svg {
		width: 18px;
		height: 18px;
	}

	.meta-local {
		display: inline-flex;
		align-items: center;
		gap: 0.5rem;
		color: #94a3b8;
		font-size: 0.9rem;
	}

	.meta-local svg {
		width: 18px;
		height: 18px;
		color: #2589ff;
	}

	.tarjeta-sistema {
		background: linear-gradient(165deg, #0d172a 0%, #070c17 100%);
		border: 1px solid rgba(37, 137, 255, 0.3);
		border-radius: 16px;
		overflow: hidden;
		box-shadow: 0 24px 60px rgba(0, 0, 0, 0.55);
	}

	.cabecera-sistema {
		display: flex;
		align-items: center;
		justify-content: space-between;
		padding: 0.95rem 1.35rem;
		background: rgba(255, 255, 255, 0.02);
		border-bottom: 1px solid rgba(148, 163, 184, 0.12);
		font-size: 0.76rem;
		font-weight: 700;
		letter-spacing: 0.08em;
		color: #94a3b8;
	}

	.estado-sistema {
		color: #38bdf8;
	}

	.bloque-sistema {
		display: flex;
		align-items: flex-start;
		gap: 1rem;
		padding: 1.35rem;
		border-bottom: 1px solid rgba(148, 163, 184, 0.1);
	}

	.icono-bloque {
		width: 42px;
		height: 42px;
		border-radius: 10px;
		flex-shrink: 0;
		display: grid;
		place-items: center;
		background: rgba(0, 112, 243, 0.14);
		border: 1px solid rgba(37, 137, 255, 0.3);
		color: #38bdf8;
	}

	.icono-bloque svg {
		width: 20px;
		height: 20px;
	}

	.bloque-sistema h2 {
		color: #ffffff;
		font-size: 1.05rem;
		margin: 0 0 0.3rem;
	}

	.bloque-sistema p {
		color: #94a3b8;
		font-size: 0.9rem;
		line-height: 1.55;
		margin: 0;
	}

	.pie-sistema {
		display: flex;
		align-items: center;
		justify-content: space-between;
		padding: 0.95rem 1.35rem;
		background: rgba(0, 112, 243, 0.08);
		font-size: 0.85rem;
		color: #cbd5e1;
	}

	.pie-sistema a {
		color: #38bdf8;
		text-decoration: none;
		font-weight: 600;
	}

	.accesos {
		padding: 3.5rem 0 5.5rem;
	}

	.encabezado-seccion {
		max-width: 640px;
		margin-bottom: 2.5rem;
	}

	.kicker {
		display: inline-block;
		color: #2589ff;
		font-size: 0.78rem;
		font-weight: 700;
		letter-spacing: 0.14em;
		margin-bottom: 0.6rem;
	}

	.encabezado-seccion h2 {
		color: #ffffff;
		font-size: clamp(1.7rem, 3.2vw, 2.35rem);
		margin: 0 0 0.75rem;
		letter-spacing: -0.02em;
	}

	.encabezado-seccion p {
		color: #94a3b8;
		margin: 0;
		font-size: 1rem;
	}

	.grid-accesos {
		display: grid;
		grid-template-columns: repeat(3, 1fr);
		gap: 1.5rem;
	}

	.tarjeta-acceso {
		background: #0b1220;
		border: 1px solid rgba(148, 163, 184, 0.14);
		border-radius: 14px;
		padding: 1.75rem;
		display: flex;
		flex-direction: column;
		transition: transform 0.22s ease, border-color 0.22s ease, background-color 0.22s ease;
	}

	.tarjeta-acceso:hover {
		transform: translateY(-4px);
		border-color: rgba(37, 137, 255, 0.55);
		background: #0e182c;
	}

	.tarjeta-acceso h3 {
		color: #ffffff;
		font-size: 1.15rem;
		margin: 0 0 0.65rem;
	}

	.tarjeta-acceso p {
		color: #94a3b8;
		font-size: 0.93rem;
		line-height: 1.65;
		margin: 0 0 1.5rem;
		flex: 1;
	}

	.enlace-tarjeta {
		display: inline-flex;
		align-items: center;
		gap: 0.45rem;
		color: #38bdf8;
		text-decoration: none;
		font-size: 0.9rem;
		font-weight: 600;
	}

	.enlace-tarjeta svg {
		width: 16px;
		height: 16px;
		transition: transform 0.2s ease;
	}

	.enlace-tarjeta:hover svg {
		transform: translateX(3px);
	}

	@media (max-width: 920px) {
		.hero-grid,
		.grid-accesos {
			grid-template-columns: 1fr;
		}

		.hero {
			padding: 3rem 0 2.5rem;
		}
	}
</style>