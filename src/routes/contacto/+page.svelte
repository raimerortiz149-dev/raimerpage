<script>
	import { resolve } from '$app/paths';

	const whatsappNumero = '829-323-5909';
	const whatsappHref =
		'https://wa.me/18293235909?text=' +
		encodeURIComponent('Hola JonathanGSM, me gustaría comunicarme con ustedes.');
</script>

<svelte:head>
	<title>Contacto | JonathanGSM — Villa Sombrero, Baní</title>
	<meta
		name="description"
		content="Comunícate con JonathanGSM por WhatsApp al 829-323-5909 o visítanos en Villa Sombrero, Baní, República Dominicana."
	/>
</svelte:head>

<section class="encabezado-contacto">
	<div class="contenedor">
		<span class="kicker">CONTACTO Y UBICACIÓN</span>
		<h1>Estamos listos para atenderte<span class="acento">.</span></h1>
		<p>
			Escríbenos directamente por WhatsApp para consultar disponibilidad, cotizar un servicio o
			coordinar la entrega de tu equipo o documento en Villa Sombrero, Baní.
		</p>
	</div>
</section>

<section class="contenido-contacto">
	<div class="contenedor grid-contacto">
		<div class="tarjeta-info">
			<div class="fila-info">
				<span class="icono-info" aria-hidden="true">
					<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
						<path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z" />
						<circle cx="12" cy="10" r="3" />
					</svg>
				</span>
				<div>
					<h2>Ubicación</h2>
					<p>Villa Sombrero, Baní, Provincia Peravia, República Dominicana.</p>
				</div>
			</div>

			<div class="fila-info">
				<span class="icono-info" aria-hidden="true">
					<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
						<path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z" />
					</svg>
				</span>
				<div>
					<h2>WhatsApp directo</h2>
					<p>
						<a href={whatsappHref} target="_blank" rel="noopener noreferrer" class="enlace-telefono">
							{whatsappNumero}
						</a>
					</p>
				</div>
			</div>

			<div class="fila-info">
				<span class="icono-info" aria-hidden="true">
					<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
						<circle cx="12" cy="12" r="10" />
						<polyline points="12 6 12 12 16 14" />
					</svg>
				</span>
				<div>
					<h2>Atención al cliente</h2>
					<p>Respuesta ágil por mensajería y atención presencial en nuestro local.</p>
				</div>
			</div>
		</div>

		<div class="tarjeta-whatsapp">
			<span class="etiqueta-wa">CANAL INMEDIATO</span>
			<h2>Hablar por WhatsApp</h2>
			<p>
				Inicia una conversación directa con <strong>JonathanGSM</strong> al{' '}
				<strong>{whatsappNumero}</strong> para consultas rápidas y seguimiento de servicios.
			</p>

			<a href={whatsappHref} target="_blank" rel="noopener noreferrer" class="btn-whatsapp">
				<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
					<path d="M21 11.5a8.38 8.38 0 0 1-.9 3.8 8.5 8.5 0 0 1-7.6 4.7 8.38 8.38 0 0 1-3.8-.9L3 21l1.9-5.7a8.38 8.38 0 0 1-.9-3.8 8.5 8.5 0 0 1 4.7-7.6 8.38 8.38 0 0 1 3.8-.9h.5a8.48 8.48 0 0 1 8 8v.5z" />
				</svg>
				<span>Abrir WhatsApp ({whatsappNumero})</span>
			</a>

			<div class="enlaces-secundarios">
				<a href={resolve('/servicios')}>Ver catálogo de servicios</a>
				<a href={resolve('/login')}>Iniciar sesión</a>
			</div>
		</div>
	</div>
</section>

<style>
	.contenedor {
		max-width: 1220px;
		margin: 0 auto;
		padding: 0 1.5rem;
	}

	.encabezado-contacto {
		padding: 4rem 0 2rem;
		background: radial-gradient(circle at 50% 0%, rgba(0, 112, 243, 0.16), transparent 60%);
	}

	.kicker {
		display: inline-block;
		color: #2589ff;
		font-size: 0.78rem;
		font-weight: 700;
		letter-spacing: 0.14em;
		margin-bottom: 0.65rem;
	}

	h1 {
		color: #ffffff;
		font-size: clamp(2.1rem, 4vw, 3.1rem);
		line-height: 1.14;
		letter-spacing: -0.025em;
		margin: 0 0 1rem;
	}

	.acento {
		color: #2589ff;
	}

	.encabezado-contacto p {
		color: #94a3b8;
		font-size: 1.04rem;
		line-height: 1.75;
		max-width: 660px;
		margin: 0;
	}

	.contenido-contacto {
		padding: 2rem 0 5.5rem;
	}

	.grid-contacto {
		display: grid;
		grid-template-columns: 1.1fr 0.9fr;
		gap: 1.75rem;
		align-items: stretch;
	}

	.tarjeta-info {
		background: #0b1220;
		border: 1px solid rgba(148, 163, 184, 0.15);
		border-radius: 16px;
		padding: 2rem;
		display: flex;
		flex-direction: column;
		justify-content: center;
		gap: 1.75rem;
	}

	.fila-info {
		display: flex;
		align-items: flex-start;
		gap: 1rem;
	}

	.icono-info {
		width: 44px;
		height: 44px;
		border-radius: 11px;
		flex-shrink: 0;
		display: grid;
		place-items: center;
		background: rgba(0, 112, 243, 0.14);
		border: 1px solid rgba(37, 137, 255, 0.35);
		color: #38bdf8;
	}

	.icono-info svg {
		width: 20px;
		height: 20px;
	}

	.fila-info h2 {
		color: #ffffff;
		font-size: 1.08rem;
		margin: 0 0 0.3rem;
	}

	.fila-info p {
		color: #94a3b8;
		font-size: 0.94rem;
		line-height: 1.6;
		margin: 0;
	}

	.enlace-telefono {
		color: #38bdf8;
		text-decoration: none;
		font-weight: 700;
		font-size: 1.05rem;
	}

	.enlace-telefono:hover {
		text-decoration: underline;
	}

	.tarjeta-whatsapp {
		background: linear-gradient(160deg, #0d1b34 0%, #070d1a 100%);
		border: 1px solid rgba(37, 137, 255, 0.42);
		border-radius: 16px;
		padding: 2.25rem 2rem;
		display: flex;
		flex-direction: column;
		justify-content: center;
		box-shadow: 0 22px 50px rgba(0, 0, 0, 0.45);
	}

	.etiqueta-wa {
		color: #38bdf8;
		font-size: 0.76rem;
		font-weight: 700;
		letter-spacing: 0.14em;
		margin-bottom: 0.65rem;
	}

	.tarjeta-whatsapp h2 {
		color: #ffffff;
		font-size: 1.55rem;
		margin: 0 0 0.75rem;
	}

	.tarjeta-whatsapp p {
		color: #94a3b8;
		font-size: 0.96rem;
		line-height: 1.7;
		margin: 0 0 1.75rem;
	}

	.tarjeta-whatsapp strong {
		color: #ffffff;
	}

	.btn-whatsapp {
		display: inline-flex;
		align-items: center;
		justify-content: center;
		gap: 0.65rem;
		padding: 0.95rem 1.4rem;
		border-radius: 10px;
		background: #0070f3;
		color: #ffffff;
		text-decoration: none;
		font-weight: 700;
		font-size: 0.95rem;
		box-shadow: 0 10px 24px rgba(0, 112, 243, 0.35);
		transition: transform 0.2s ease, background-color 0.2s ease;
	}

	.btn-whatsapp svg {
		width: 19px;
		height: 19px;
	}

	.btn-whatsapp:hover {
		background: #1d84ff;
		transform: translateY(-2px);
	}

	.enlaces-secundarios {
		display: flex;
		flex-wrap: wrap;
		gap: 1.25rem;
		margin-top: 1.5rem;
		padding-top: 1.25rem;
		border-top: 1px solid rgba(148, 163, 184, 0.14);
	}

	.enlaces-secundarios a {
		color: #cbd5e1;
		text-decoration: none;
		font-size: 0.88rem;
		font-weight: 500;
	}

	.enlaces-secundarios a:hover {
		color: #38bdf8;
	}

	@media (max-width: 900px) {
		.grid-contacto {
			grid-template-columns: 1fr;
		}
	}
</style>