<script>
	const telefonoBase = 'https://wa.me/18293235909?text=';

	const servicios = [
		{
			codigo: '01',
			icono: 'celular',
			titulo: 'Reparación de celulares',
			descripcion:
				'Diagnóstico y reparación de fallas de hardware y software en equipos móviles, incluyendo pantallas, baterías, puertos de carga y rendimiento general.'
		},
		{
			codigo: '02',
			icono: 'microsoldadura',
			titulo: 'Microsoldaduras',
			descripcion:
				'Intervenciones electrónicas de precisión a nivel de placa para circuitos integrados, pistas dañadas, conectores y recuperación de equipos con averías complejas.'
		},
		{
			codigo: '03',
			icono: 'impresion',
			titulo: 'Copias e impresiones',
			descripcion:
				'Copiado y reproducción impresa con nitidez y consistencia para tareas escolares, expedientes, formularios y documentación diaria.'
		},
		{
			codigo: '04',
			icono: 'digitacion',
			titulo: 'Digitación y digitalización',
			descripcion:
				'Transcripción limpia de textos y escaneo ordenado de documentos físicos a formatos digitales listos para compartir, archivar o imprimir.'
		},
		{
			codigo: '05',
			icono: 'contratos',
			titulo: 'Contratos y documentos',
			descripcion:
				'Redacción, estructuración y preparación formal de contratos, acuerdos, constancias y documentos de uso personal o comercial.'
		},
		{
			codigo: '06',
			icono: 'papeleria',
			titulo: 'Papelería y plastificación',
			descripcion:
				'Suministros esenciales de papelería y plastificado protector para cédulas, carnets, certificados y documentos importantes.'
		}
	];

	function enlaceServicio(titulo) {
		return `${telefonoBase}${encodeURIComponent(`Hola JonathanGSM, quisiera consultar sobre el servicio de ${titulo}.`)}`;
	}
</script>

<svelte:head>
	<title>Servicios | JonathanGSM — Villa Sombrero, Baní</title>
	<meta
		name="description"
		content="Reparación de celulares, microsoldaduras, copias e impresiones, digitación y digitalización, contratos y documentos, y papelería y plastificación en JonathanGSM."
	/>
</svelte:head>

<section class="encabezado-pagina">
	<div class="contenedor">
		<span class="kicker">CATÁLOGO DE SERVICIOS</span>
		<h1>Soluciones diseñadas para tu día a día<span class="acento">.</span></h1>
		<p>
			Reunimos soporte técnico especializado en dispositivos móviles y servicios de oficina y
			documentación en un espacio confiable en Villa Sombrero, Baní.
		</p>
	</div>
</section>

<section class="listado-servicios">
	<div class="contenedor">
		<div class="grid-servicios">
			{#each servicios as servicio}
				<article class="tarjeta-servicio">
					<div class="cabecera-tarjeta">
						<span class="icono-servicio" aria-hidden="true">
							{#if servicio.icono === 'celular'}
								<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
									<rect x="6" y="2.5" width="12" height="19" rx="2.5" />
									<line x1="12" y1="18" x2="12.01" y2="18" />
								</svg>
							{:else if servicio.icono === 'microsoldadura'}
								<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
									<rect x="4" y="4" width="16" height="16" rx="2" />
									<rect x="9" y="9" width="6" height="6" />
									<line x1="9" y1="1" x2="9" y2="4" />
									<line x1="15" y1="1" x2="15" y2="4" />
									<line x1="9" y1="20" x2="9" y2="23" />
									<line x1="15" y1="20" x2="15" y2="23" />
									<line x1="20" y1="9" x2="23" y2="9" />
									<line x1="20" y1="14" x2="23" y2="14" />
									<line x1="1" y1="9" x2="4" y2="9" />
									<line x1="1" y1="14" x2="4" y2="14" />
								</svg>
							{:else if servicio.icono === 'impresion'}
								<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
									<polyline points="6 9 6 2 18 2 18 9" />
									<path d="M6 18H4a2 2 0 0 1-2-2v-5a2 2 0 0 1 2-2h16a2 2 0 0 1 2 2v5a2 2 0 0 1-2 2h-2" />
									<rect x="6" y="14" width="12" height="8" />
								</svg>
							{:else if servicio.icono === 'digitacion'}
								<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
									<rect x="2" y="4" width="20" height="14" rx="2" />
									<line x1="8" y1="21" x2="16" y2="21" />
									<line x1="12" y1="18" x2="12" y2="21" />
								</svg>
							{:else if servicio.icono === 'contratos'}
								<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
									<path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z" />
									<polyline points="14 2 14 8 20 8" />
									<line x1="8" y1="13" x2="16" y2="13" />
									<line x1="8" y1="17" x2="14" y2="17" />
								</svg>
							{:else}
								<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
									<path d="M4 19.5A2.5 2.5 0 0 1 6.5 17H20" />
									<path d="M6.5 2H20v20H6.5A2.5 2.5 0 0 1 4 19.5v-15A2.5 2.5 0 0 1 6.5 2z" />
								</svg>
							{/if}
						</span>
						<span class="codigo-servicio">{servicio.codigo}</span>
					</div>

					<h2>{servicio.titulo}</h2>
					<p>{servicio.descripcion}</p>

					<a
						href={enlaceServicio(servicio.titulo)}
						target="_blank"
						rel="noopener noreferrer"
						class="btn-consultar"
					>
						<span>Consultar por WhatsApp</span>
						<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
							<line x1="7" y1="17" x2="17" y2="7" />
							<polyline points="7 7 17 7 17 17" />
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

	.encabezado-pagina {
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
		max-width: 760px;
	}

	.acento {
		color: #2589ff;
	}

	.encabezado-pagina p {
		color: #94a3b8;
		font-size: 1.04rem;
		line-height: 1.75;
		max-width: 680px;
		margin: 0;
	}

	.listado-servicios {
		padding: 2rem 0 5.5rem;
	}

	.grid-servicios {
		display: grid;
		grid-template-columns: repeat(3, 1fr);
		gap: 1.5rem;
	}

	.tarjeta-servicio {
		background: #0b1220;
		border: 1px solid rgba(148, 163, 184, 0.15);
		border-radius: 16px;
		padding: 1.85rem;
		display: flex;
		flex-direction: column;
		transition: transform 0.22s ease, border-color 0.22s ease, background-color 0.22s ease, box-shadow 0.22s ease;
	}

	.tarjeta-servicio:hover {
		transform: translateY(-5px);
		border-color: rgba(37, 137, 255, 0.6);
		background: #0e182d;
		box-shadow: 0 18px 36px rgba(0, 0, 0, 0.42);
	}

	.cabecera-tarjeta {
		display: flex;
		align-items: center;
		justify-content: space-between;
		margin-bottom: 1.35rem;
	}

	.icono-servicio {
		width: 46px;
		height: 46px;
		border-radius: 12px;
		display: grid;
		place-items: center;
		background: rgba(0, 112, 243, 0.14);
		border: 1px solid rgba(37, 137, 255, 0.35);
		color: #38bdf8;
	}

	.icono-servicio svg {
		width: 22px;
		height: 22px;
	}

	.codigo-servicio {
		font-size: 0.82rem;
		font-weight: 700;
		color: #64748b;
		letter-spacing: 0.08em;
	}

	.tarjeta-servicio h2 {
		color: #ffffff;
		font-size: 1.2rem;
		margin: 0 0 0.7rem;
	}

	.tarjeta-servicio p {
		color: #94a3b8;
		font-size: 0.94rem;
		line-height: 1.7;
		margin: 0 0 1.6rem;
		flex: 1;
	}

	.btn-consultar {
		display: inline-flex;
		align-items: center;
		justify-content: space-between;
		padding: 0.78rem 1rem;
		border-radius: 10px;
		background: rgba(0, 112, 243, 0.12);
		border: 1px solid rgba(37, 137, 255, 0.32);
		color: #ffffff;
		text-decoration: none;
		font-size: 0.88rem;
		font-weight: 600;
		transition: background-color 0.2s ease, border-color 0.2s ease;
	}

	.btn-consultar svg {
		width: 16px;
		height: 16px;
		color: #38bdf8;
	}

	.btn-consultar:hover {
		background: #0070f3;
		border-color: #2589ff;
	}

	.btn-consultar:hover svg {
		color: #ffffff;
	}

	@media (max-width: 980px) {
		.grid-servicios {
			grid-template-columns: repeat(2, 1fr);
		}
	}

	@media (max-width: 640px) {
		.grid-servicios {
			grid-template-columns: 1fr;
		}
	}
</style>