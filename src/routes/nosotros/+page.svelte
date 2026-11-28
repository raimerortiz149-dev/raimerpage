<script>
	import { resolve } from '$app/paths';

	const whatsappUrl =
		'https://wa.me/18293235909?text=' +
		encodeURIComponent('Hola JonathanGSM, me gustaría conversar con ustedes.');

	const valores = [
		{
			titulo: 'Responsabilidad técnica',
			descripcion:
				'Abordamos cada reparación y cada documento con cuidado, orden y claridad en lo que se realiza.'
		},
		{
			titulo: 'Trato cercano y honesto',
			descripcion:
				'Ofrecemos orientación directa a cada cliente en Villa Sombrero y Baní, sin rodeos ni promesas vacías.'
		},
		{
			titulo: 'Agilidad y resolutividad',
			descripcion:
				'Buscamos que resuelvas tus necesidades tecnológicas o documentales de forma práctica y oportuna.'
		}
	];
</script>

<svelte:head>
	<title>Nosotros | JonathanGSM — Villa Sombrero, Baní</title>
	<meta
		name="description"
		content="Conoce a JonathanGSM, nuestro propósito y nuestro compromiso con los clientes en Villa Sombrero, Baní, República Dominicana."
	/>
</svelte:head>

<section class="nosotros-hero">
	<div class="contenedor nosotros-grid">
		<div class="nosotros-texto">
			<span class="kicker">SOBRE JONATHANGSM</span>
			<h1>Comprometidos con soluciones claras y confiables<span class="acento">.</span></h1>
			<p>
				<strong>JonathanGSM</strong> nace con el propósito de ofrecer a la comunidad de Villa
				Sombrero, Baní, un espacio confiable donde resolver tanto fallas técnicas de dispositivos
				móviles como gestiones cotidianas de documentos y papelería.
			</p>
			<p>
				Creemos en un servicio serio, accesible y bien ejecutado: desde una reparación o trabajo
				de microsoldadura hasta la preparación de un contrato, impresión o digitalización, cada
				detalle importa para que el cliente tenga tranquilidad.
			</p>

			<div class="acciones">
				<a href={resolve('/servicios')} class="btn-primario">Ver todos los servicios</a>
				<a href={whatsappUrl} target="_blank" rel="noopener noreferrer" class="btn-secundario">
					Escribir por WhatsApp
				</a>
			</div>
		</div>

		<div class="panel-identidad">
			<div class="tarjeta-identidad">
				<span class="sigla" aria-hidden="true">J</span>
				<h2>JonathanGSM</h2>
				<p class="sub-identidad">Tecnología • Precisión • Servicio</p>
				<div class="divisor"></div>
				<div class="dato-identidad">
					<span>Ubicación</span>
					<strong>Villa Sombrero, Baní, RD</strong>
				</div>
				<div class="dato-identidad">
					<span>Canal directo</span>
					<strong>829-323-5909</strong>
				</div>
			</div>
		</div>
	</div>
</section>

<section class="compromiso">
	<div class="contenedor">
		<div class="encabezado-valores">
			<span class="kicker">NUESTRO COMPROMISO</span>
			<h2>Lo que guía nuestro trabajo cada día</h2>
		</div>

		<div class="grid-valores">
			{#each valores as valor}
				<article class="tarjeta-valor">
					<h3>{valor.titulo}</h3>
					<p>{valor.descripcion}</p>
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

	.nosotros-hero {
		padding: 4rem 0 3rem;
		background: radial-gradient(circle at 75% 20%, rgba(0, 112, 243, 0.16), transparent 48%);
	}

	.nosotros-grid {
		display: grid;
		grid-template-columns: 1.2fr 0.8fr;
		gap: 3rem;
		align-items: center;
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
		font-size: clamp(2.05rem, 3.8vw, 3rem);
		line-height: 1.15;
		letter-spacing: -0.025em;
		margin: 0 0 1.2rem;
	}

	.acento {
		color: #2589ff;
	}

	.nosotros-texto p {
		color: #94a3b8;
		font-size: 1rem;
		line-height: 1.8;
		margin: 0 0 1.1rem;
	}

	.nosotros-texto strong {
		color: #ffffff;
	}

	.acciones {
		display: flex;
		flex-wrap: wrap;
		gap: 1rem;
		margin-top: 1.75rem;
	}

	.btn-primario,
	.btn-secundario {
		display: inline-flex;
		align-items: center;
		justify-content: center;
		padding: 0.88rem 1.45rem;
		border-radius: 10px;
		text-decoration: none;
		font-weight: 600;
		font-size: 0.92rem;
		transition: transform 0.2s ease, background-color 0.2s ease, border-color 0.2s ease;
	}

	.btn-primario {
		background: #0070f3;
		color: #ffffff;
	}

	.btn-primario:hover {
		background: #1d84ff;
		transform: translateY(-2px);
	}

	.btn-secundario {
		background: #0b1324;
		color: #ffffff;
		border: 1px solid rgba(148, 163, 184, 0.24);
	}

	.btn-secundario:hover {
		border-color: #2589ff;
		background: #101c33;
		transform: translateY(-2px);
	}

	.tarjeta-identidad {
		background: linear-gradient(160deg, #0d182e 0%, #070c17 100%);
		border: 1px solid rgba(37, 137, 255, 0.34);
		border-radius: 18px;
		padding: 2.25rem 1.85rem;
		text-align: center;
		box-shadow: 0 24px 55px rgba(0, 0, 0, 0.5);
	}

	.sigla {
		display: inline-grid;
		place-items: center;
		width: 68px;
		height: 68px;
		border-radius: 18px;
		margin: 0 auto 1rem;
		background: rgba(0, 112, 243, 0.16);
		border: 1px solid rgba(37, 137, 255, 0.45);
		color: #38bdf8;
		font-size: 2.1rem;
		font-weight: 900;
	}

	.tarjeta-identidad h2 {
		color: #ffffff;
		font-size: 1.5rem;
		margin: 0 0 0.35rem;
	}

	.sub-identidad {
		color: #94a3b8;
		font-size: 0.85rem;
		margin: 0;
	}

	.divisor {
		height: 1px;
		background: rgba(148, 163, 184, 0.14);
		margin: 1.5rem 0;
	}

	.dato-identidad {
		display: flex;
		justify-content: space-between;
		align-items: center;
		gap: 1rem;
		font-size: 0.9rem;
		padding: 0.45rem 0;
	}

	.dato-identidad span {
		color: #94a3b8;
	}

	.dato-identidad strong {
		color: #ffffff;
	}

	.compromiso {
		padding: 2.5rem 0 5.5rem;
	}

	.encabezado-valores {
		margin-bottom: 2rem;
	}

	.encabezado-valores h2 {
		color: #ffffff;
		font-size: clamp(1.6rem, 3vw, 2.2rem);
		margin: 0;
	}

	.grid-valores {
		display: grid;
		grid-template-columns: repeat(3, 1fr);
		gap: 1.5rem;
	}

	.tarjeta-valor {
		background: #0b1220;
		border: 1px solid rgba(148, 163, 184, 0.15);
		border-radius: 14px;
		padding: 1.75rem;
		transition: transform 0.2s ease, border-color 0.2s ease;
	}

	.tarjeta-valor:hover {
		transform: translateY(-4px);
		border-color: rgba(37, 137, 255, 0.5);
	}

	.tarjeta-valor h3 {
		color: #ffffff;
		font-size: 1.12rem;
		margin: 0 0 0.65rem;
	}

	.tarjeta-valor p {
		color: #94a3b8;
		font-size: 0.93rem;
		line-height: 1.7;
		margin: 0;
	}

	@media (max-width: 900px) {
		.nosotros-grid,
		.grid-valores {
			grid-template-columns: 1fr;
		}
	}
</style>