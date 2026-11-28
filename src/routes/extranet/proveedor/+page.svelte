<script>
	import { onMount } from 'svelte';
	import { goto } from '$app/navigation';
	import { supabase } from '#lib/supabase.js';

	let cargando = $state(true);
	let guardando = $state(false);
	let usuario = $state(null);
	let seccion = $state('productos');
	let mensaje = $state('');
	let tipoMensaje = $state('success');
	let menuMovilAbierto = $state(false);

	let productos = $state([]);
	let pedidos = $state([]);
	let detalles = $state([]);
	let entregas = $state([]);

	let mostrarFormulario = $state(false);
	let productoEditando = $state(null);

	let formularioProducto = $state({
		nombre: '',
		descripcion: '',
		categoria: '',
		precio: '',
		stock: ''
	});

	let formularioEntrega = $state({
		pedido_id: '',
		codigo_seguimiento: '',
		estado: 'Pendiente',
		observaciones: ''
	});

	const formatoPrecio = (valor) =>
		new Intl.NumberFormat('es-DO', {
			style: 'currency',
			currency: 'DOP'
		}).format(Number(valor || 0));

	const formatoFecha = (fecha) =>
		fecha
			? new Date(fecha).toLocaleDateString('es-DO', {
					day: '2-digit',
					month: 'short',
					year: 'numeric'
				})
			: 'No disponible';

	function notificar(texto, tipo = 'success') {
		mensaje = texto;
		tipoMensaje = tipo;
		setTimeout(() => {
			if (mensaje === texto) mensaje = '';
		}, 4000);
	}

	async function cargarDatos() {
		const { data: productosData, error: errorProductos } = await supabase
			.from('proveedor_productos')
			.select('*')
			.order('created_at', { ascending: false });

		if (errorProductos) throw errorProductos;
		productos = productosData || [];

		const { data: pedidosData, error: errorPedidos } = await supabase
			.from('proveedor_pedidos')
			.select('*')
			.order('created_at', { ascending: false });

		if (errorPedidos) throw errorPedidos;
		pedidos = pedidosData || [];

		const idsPedidos = pedidos.map((pedido) => pedido.id);

		if (idsPedidos.length) {
			const { data: detallesData, error: errorDetalles } = await supabase
				.from('proveedor_pedido_detalles')
				.select('*')
				.in('pedido_id', idsPedidos);

			if (errorDetalles) throw errorDetalles;
			detalles = detallesData || [];
		} else {
			detalles = [];
		}

		const { data: entregasData, error: errorEntregas } = await supabase
			.from('proveedor_entregas')
			.select('*')
			.order('created_at', { ascending: false });

		if (errorEntregas) throw errorEntregas;
		entregas = entregasData || [];
	}

	async function iniciarPanel() {
		cargando = true;

		try {
			const { data: { user }, error } = await supabase.auth.getUser();

			if (error || !user) {
				await goto('/extranet');
				return;
			}

			const { data: perfil, error: errorPerfil } = await supabase
				.from('clientes')
				.select('id, nombre, email, telefono, rol')
				.eq('id', user.id)
				.single();

			if (errorPerfil || !perfil) {
				notificar('No se pudo cargar tu perfil.', 'error');
				return;
			}

			if (perfil.rol !== 'proveedor') {
				if (perfil.rol === 'admin') await goto('/admin');
				else if (perfil.rol === 'empleado') await goto('/intranet/dashboard');
				else await goto('/extranet/dashboard');
				return;
			}

			usuario = perfil;
			await cargarDatos();
		} catch (error) {
			console.error(error);
			notificar('Ocurrió un error al cargar el panel.', 'error');
		} finally {
			cargando = false;
		}
	}

	onMount(() => {
		iniciarPanel();
	});

	function nuevoProducto() {
		productoEditando = null;
		formularioProducto = {
			nombre: '',
			descripcion: '',
			categoria: '',
			precio: '',
			stock: ''
		};
		mostrarFormulario = true;
	}

	function editarProducto(producto) {
		productoEditando = producto;
		formularioProducto = {
			nombre: producto.nombre || '',
			descripcion: producto.descripcion || '',
			categoria: producto.categoria || '',
			precio: String(producto.precio ?? ''),
			stock: String(producto.stock ?? '')
		};
		mostrarFormulario = true;
	}

	function cerrarFormulario() {
		mostrarFormulario = false;
		productoEditando = null;
	}

	async function guardarProducto() {
		if (!formularioProducto.nombre.trim()) {
			notificar('Escribe el nombre del producto.', 'error');
			return;
		}

		const precio = Number(formularioProducto.precio);
		const stock = Number(formularioProducto.stock);

		if (!Number.isFinite(precio) || precio < 0 || !Number.isInteger(stock) || stock < 0) {
			notificar('Revisa el precio y la cantidad disponible.', 'error');
			return;
		}

		guardando = true;

		const datos = {
			nombre: formularioProducto.nombre.trim(),
			descripcion: formularioProducto.descripcion.trim(),
			categoria: formularioProducto.categoria.trim(),
			precio,
			stock,
			updated_at: new Date().toISOString()
		};

		try {
			if (productoEditando) {
				const { error } = await supabase
					.from('proveedor_productos')
					.update(datos)
					.eq('id', productoEditando.id);

				if (error) throw error;
				notificar('Producto actualizado correctamente.');
			} else {
				const { error } = await supabase
					.from('proveedor_productos')
					.insert({
						...datos,
						proveedor_id: usuario.id,
						estado_aprobacion: 'Pendiente',
						activo: true
					});

				if (error) throw error;
				notificar('Producto registrado. Está pendiente de aprobación.');
			}

			cerrarFormulario();
			await cargarDatos();
		} catch (error) {
			console.error(error);
			notificar('No se pudo guardar el producto: ' + error.message, 'error');
		} finally {
			guardando = false;
		}
	}

	async function eliminarProducto(producto) {
		if (!confirm(`¿Seguro que deseas eliminar "${producto.nombre}"?`)) return;

		try {
			const { error } = await supabase
				.from('proveedor_productos')
				.delete()
				.eq('id', producto.id);

			if (error) throw error;

			notificar('Producto eliminado.');
			await cargarDatos();
		} catch (error) {
			console.error(error);
			notificar('No se pudo eliminar el producto.', 'error');
		}
	}

	async function responderPedido(pedido, estado) {
		if (estado === 'Rechazado' && !confirm('¿Deseas rechazar este pedido?')) return;

		try {
			const { error } = await supabase
				.from('proveedor_pedidos')
				.update({
					estado,
					updated_at: new Date().toISOString()
				})
				.eq('id', pedido.id);

			if (error) throw error;

			notificar(`Pedido ${estado.toLowerCase()}.`);
			await cargarDatos();
		} catch (error) {
			console.error(error);
			notificar('No se pudo actualizar el pedido.', 'error');
		}
	}

	function abrirEntrega(pedido) {
		const entregaExistente = entregas.find((item) => item.pedido_id === pedido.id);

		formularioEntrega = {
			pedido_id: pedido.id,
			codigo_seguimiento: entregaExistente?.codigo_seguimiento || '',
			estado: entregaExistente?.estado || 'Pendiente',
			observaciones: entregaExistente?.observaciones || ''
		};

		seccion = 'entregas';
		menuMovilAbierto = false;
	}

	async function guardarEntrega() {
		if (!formularioEntrega.pedido_id) {
			notificar('Selecciona un pedido.', 'error');
			return;
		}

		guardando = true;

		try {
			const entregaExistente = entregas.find(
				(item) => item.pedido_id === formularioEntrega.pedido_id
			);

			const datos = {
				pedido_id: formularioEntrega.pedido_id,
				proveedor_id: usuario.id,
				codigo_seguimiento: formularioEntrega.codigo_seguimiento.trim() || null,
				estado: formularioEntrega.estado,
				observaciones: formularioEntrega.observaciones.trim() || null,
				updated_at: new Date().toISOString(),
				fecha_envio:
					formularioEntrega.estado === 'En camino'
						? entregaExistente?.fecha_envio || new Date().toISOString()
						: entregaExistente?.fecha_envio || null,
				fecha_entrega:
					formularioEntrega.estado === 'Entregado'
						? new Date().toISOString()
						: null
			};

			const { error } = await supabase
				.from('proveedor_entregas')
				.upsert(datos, { onConflict: 'pedido_id' });

			if (error) throw error;

			notificar('Información de entrega guardada.');
			formularioEntrega = {
				pedido_id: '',
				codigo_seguimiento: '',
				estado: 'Pendiente',
				observaciones: ''
			};
			await cargarDatos();
		} catch (error) {
			console.error(error);
			notificar('No se pudo guardar la entrega: ' + error.message, 'error');
		} finally {
			guardando = false;
		}
	}

	async function cerrarSesion() {
		await supabase.auth.signOut();
		await goto('/extranet');
	}

	function detallesDePedido(pedidoId) {
		return detalles.filter((detalle) => detalle.pedido_id === pedidoId);
	}

	function entregaDePedido(pedidoId) {
		return entregas.find((entrega) => entrega.pedido_id === pedidoId);
	}

	function cambiarSeccion(nuevaSeccion) {
		seccion = nuevaSeccion;
		menuMovilAbierto = false;
	}

	const pendientes = $derived(pedidos.filter((p) => p.estado === 'Pendiente').length);
	const aprobados = $derived(productos.filter((p) => p.estado_aprobacion === 'Aprobado').length);
	const entregasActivas = $derived(
		entregas.filter((e) => e.estado !== 'Entregado').length
	);
</script>

<svelte:head>
	<title>Portal de Proveedores | JonathanGSM</title>
	<meta
		name="description"
		content="Gestiona tus productos, pedidos y entregas en JonathanGSM."
	/>
</svelte:head>

{#if cargando}
	<div class="pantalla-carga">
		<div class="loader-box">
			<div class="loader" aria-hidden="true"></div>
			<span class="loader-kicker">JONATHANGSM ENTERPRISE</span>
			<p>Preparando tu espacio de trabajo...</p>
		</div>
	</div>
{:else if usuario}
	<div class="portal">
		{#if menuMovilAbierto}
			<div
				class="sidebar-backdrop"
				role="presentation"
				onclick={() => (menuMovilAbierto = false)}
			></div>
		{/if}

		<aside class="sidebar" class:abierta={menuMovilAbierto} aria-label="Navegación principal de proveedores">
			<div class="marca">
				<div class="marca-icono" aria-hidden="true">
					<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
						<path d="M12 2L3 7v10l9 5 9-5V7l-9-5z" />
						<path d="M12 22V12" />
						<path d="M21 7l-9 5-9-5" />
					</svg>
				</div>
				<div>
					<strong>JonathanGSM</strong>
					<span>PORTAL DE PROVEEDORES</span>
				</div>
				<button
					type="button"
					class="cerrar-sidebar-movil"
					onclick={() => (menuMovilAbierto = false)}
					aria-label="Cerrar menú lateral"
				>
					<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
						<line x1="18" y1="6" x2="6" y2="18" />
						<line x1="6" y1="6" x2="18" y2="18" />
					</svg>
				</button>
			</div>

			<div class="perfil-mini">
				<div class="avatar" aria-hidden="true">{usuario.nombre?.charAt(0)?.toUpperCase() || 'P'}</div>
				<div class="perfil-texto">
					<strong>{usuario.nombre}</strong>
					<span>Proveedor homologado</span>
				</div>
			</div>

			<span class="nav-titulo">GESTIÓN OPERATIVA</span>

			<nav>
				<button
					type="button"
					class:activo={seccion === 'productos'}
					onclick={() => cambiarSeccion('productos')}
				>
					<span class="nav-icono" aria-hidden="true">
						<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9">
							<rect x="3" y="3" width="7" height="7" rx="1.5" />
							<rect x="14" y="3" width="7" height="7" rx="1.5" />
							<rect x="14" y="14" width="7" height="7" rx="1.5" />
							<rect x="3" y="14" width="7" height="7" rx="1.5" />
						</svg>
					</span>
					<span class="nav-texto">Productos</span>
					{#if seccion === 'productos'}
						<svg class="nav-flecha" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
							<polyline points="9 18 15 12 9 6" />
						</svg>
					{/if}
				</button>

				<button
					type="button"
					class:activo={seccion === 'pedidos'}
					onclick={() => cambiarSeccion('pedidos')}
				>
					<span class="nav-icono" aria-hidden="true">
						<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9">
							<path d="M9 5H7a2 2 0 0 0-2 2v12a2 2 0 0 0 2 2h10a2 2 0 0 0 2-2V7a2 2 0 0 0-2-2h-2" />
							<rect x="9" y="3" width="6" height="4" rx="1" />
							<line x1="9" y1="12" x2="15" y2="12" />
							<line x1="9" y1="16" x2="13" y2="16" />
						</svg>
					</span>
					<span class="nav-texto">Pedidos</span>
					{#if pendientes > 0}<span class="contador">{pendientes}</span>{/if}
				</button>

				<button
					type="button"
					class:activo={seccion === 'entregas'}
					onclick={() => cambiarSeccion('entregas')}
				>
					<span class="nav-icono" aria-hidden="true">
						<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9">
							<rect x="1" y="3" width="15" height="13" rx="1.5" />
							<polygon points="16 8 20 8 23 11 23 16 16 16 16 8" />
							<circle cx="5.5" cy="18.5" r="2.5" />
							<circle cx="18.5" cy="18.5" r="2.5" />
						</svg>
					</span>
					<span class="nav-texto">Entregas</span>
					{#if entregasActivas > 0}<span class="contador neutro">{entregasActivas}</span>{/if}
				</button>
			</nav>

			<div class="sidebar-inferior">
				<div class="ayuda">
					<div class="ayuda-cabecera">
						<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
							<circle cx="12" cy="12" r="10" />
							<path d="M9.09 9a3 3 0 0 1 5.83 1c0 2-3 3-3 3" />
							<line x1="12" y1="17" x2="12.01" y2="17" />
						</svg>
						<strong>Soporte a proveedores</strong>
					</div>
					<p>¿Necesitas asistencia con tu catálogo, órdenes o despachos?</p>
					<a href="https://wa.me/18293235909" target="_blank" rel="noreferrer">
						<span>Contactar soporte</span>
						<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
							<line x1="7" y1="17" x2="17" y2="7" />
							<polyline points="7 7 17 7 17 17" />
						</svg>
					</a>
				</div>

				<button type="button" class="cerrar-sesion" onclick={cerrarSesion}>
					<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
						<path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4" />
						<polyline points="16 17 21 12 16 7" />
						<line x1="21" y1="12" x2="9" y2="12" />
					</svg>
					<span>Cerrar sesión</span>
				</button>
			</div>
		</aside>

		<main class="contenido">
			<header class="barra-superior">
				<div class="barra-izquierda">
					<button
						type="button"
						class="boton-menu-movil"
						onclick={() => (menuMovilAbierto = true)}
						aria-label="Abrir menú de navegación"
					>
						<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
							<line x1="3" y1="6" x2="21" y2="6" />
							<line x1="3" y1="12" x2="21" y2="12" />
							<line x1="3" y1="18" x2="21" y2="18" />
						</svg>
					</button>

					<div>
						<span class="ubicacion">PORTAL / PROVEEDORES / {seccion.toUpperCase()}</span>
						<h1>
							{seccion === 'productos'
								? 'Mis productos'
								: seccion === 'pedidos'
									? 'Mis pedidos'
									: 'Gestión de entregas'}
						</h1>
					</div>
				</div>

				<div class="usuario-superior">
					<span class="estado-cuenta">
						<i aria-hidden="true"></i>
						Cuenta activa
					</span>
					<div class="usuario-meta-texto">
						<strong>{usuario.nombre}</strong>
						<span>{usuario.email}</span>
					</div>
					<div class="avatar pequeno" aria-hidden="true">
						{usuario.nombre?.charAt(0)?.toUpperCase() || 'P'}
					</div>
				</div>
			</header>

			{#if mensaje}
				<div
					class="mensaje"
					class:mensaje-error={tipoMensaje === 'error'}
					role={tipoMensaje === 'error' ? 'alert' : 'status'}
				>
					<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
						{#if tipoMensaje === 'error'}
							<circle cx="12" cy="12" r="10" />
							<line x1="12" y1="8" x2="12" y2="12" />
							<line x1="12" y1="16" x2="12.01" y2="16" />
						{:else}
							<path d="M22 11.08V12a10 10 0 1 1-5.93-9.14" />
							<polyline points="22 4 12 14.01 9 11.01" />
						{/if}
					</svg>
					<span>{mensaje}</span>
				</div>
			{/if}

			<section class="bienvenida" aria-label="Resumen de bienvenida">
				<div class="bienvenida-contenido">
					<span class="etiqueta">ESPACIO CORPORATIVO DEL PROVEEDOR</span>
					<h2>Hola, {usuario.nombre?.split(' ')[0] || 'proveedor'}.</h2>
					<p>Administra tu catálogo, responde pedidos y mantén el seguimiento de tus entregas en JonathanGSM.</p>
				</div>
				<div class="bienvenida-meta">
					<span class="fecha-etiqueta">FECHA ACTUAL</span>
					<div class="fecha-hoy">{formatoFecha(new Date().toISOString())}</div>
				</div>
			</section>

			<div class="resumen" role="region" aria-label="Indicadores clave">
				<div class="resumen-card">
					<span class="resumen-icono azul" aria-hidden="true">
						<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
							<path d="M21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73l7 4a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16z" />
						</svg>
					</span>
					<div>
						<span>Productos registrados</span>
						<strong>{productos.length}</strong>
					</div>
				</div>

				<div class="resumen-card">
					<span class="resumen-icono verde" aria-hidden="true">
						<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
							<polyline points="20 6 9 17 4 12" />
						</svg>
					</span>
					<div>
						<span>Productos aprobados</span>
						<strong>{aprobados}</strong>
					</div>
				</div>

				<div class="resumen-card">
					<span class="resumen-icono naranja" aria-hidden="true">
						<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
							<circle cx="12" cy="12" r="10" />
							<polyline points="12 6 12 12 16 14" />
						</svg>
					</span>
					<div>
						<span>Pedidos pendientes</span>
						<strong>{pendientes}</strong>
					</div>
				</div>

				<div class="resumen-card">
					<span class="resumen-icono morado" aria-hidden="true">
						<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
							<rect x="1" y="3" width="15" height="13" rx="1.5" />
							<polygon points="16 8 20 8 23 11 23 16 16 16 16 8" />
							<circle cx="5.5" cy="18.5" r="2.5" />
							<circle cx="18.5" cy="18.5" r="2.5" />
						</svg>
					</span>
					<div>
						<span>Entregas activas</span>
						<strong>{entregasActivas}</strong>
					</div>
				</div>
			</div>

			{#if seccion === 'productos'}
				<div class="seccion-cabecera">
					<div>
						<h2>Catálogo de productos</h2>
						<p>Registra y administra los productos disponibles para suministro a JonathanGSM.</p>
					</div>
					<button type="button" class="boton-principal" onclick={nuevoProducto}>
						<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" aria-hidden="true">
							<line x1="12" y1="5" x2="12" y2="19" />
							<line x1="5" y1="12" x2="19" y2="12" />
						</svg>
						<span>Agregar producto</span>
					</button>
				</div>

				<div class="aviso">
					<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
						<circle cx="12" cy="12" r="10" />
						<line x1="12" y1="16" x2="12" y2="12" />
						<line x1="12" y1="8" x2="12.01" y2="8" />
					</svg>
					<div>
						<strong>Proceso de aprobación</strong>
						<p>Los productos nuevos serán revisados por el administrador antes de quedar aprobados para el catálogo.</p>
					</div>
				</div>

				<div class="tabla-contenedor">
					{#if productos.length}
						<table>
							<thead>
								<tr>
									<th>Producto</th>
									<th>Categoría</th>
									<th>Precio</th>
									<th>Stock</th>
									<th>Estado</th>
									<th>Acciones</th>
								</tr>
							</thead>
							<tbody>
								{#each productos as producto (producto.id)}
									<tr>
										<td class="celda-principal">
											<strong>{producto.nombre}</strong>
											<small>{producto.descripcion || 'Sin descripción'}</small>
										</td>
										<td>
											<span class="categoria-pill">{producto.categoria || 'General'}</span>
										</td>
										<td class="precio-celda">{formatoPrecio(producto.precio)}</td>
										<td class="stock-celda">{producto.stock}</td>
										<td>
											<span
												class="estado"
												class:aprobado={producto.estado_aprobacion === 'Aprobado'}
												class:rechazado={producto.estado_aprobacion === 'Rechazado'}
											>
												<span class="punto-estado" aria-hidden="true"></span>
												{producto.estado_aprobacion}
											</span>
										</td>
										<td>
											<div class="acciones">
												<button type="button" class="accion" onclick={() => editarProducto(producto)}>
													Editar
												</button>
												<button type="button" class="accion eliminar" onclick={() => eliminarProducto(producto)}>
													Eliminar
												</button>
											</div>
										</td>
									</tr>
								{/each}
							</tbody>
						</table>
					{:else}
						<div class="vacio">
							<div class="vacio-icono" aria-hidden="true">
								<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
									<path d="M21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73l7 4a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16z" />
								</svg>
							</div>
							<h3>Aún no tienes productos</h3>
							<p>Agrega tu primer producto para comenzar a trabajar con JonathanGSM.</p>
							<button type="button" class="boton-principal" onclick={nuevoProducto}>
								Agregar mi primer producto
							</button>
						</div>
					{/if}
				</div>

			{:else if seccion === 'pedidos'}
				<div class="seccion-cabecera">
					<div>
						<h2>Pedidos recibidos</h2>
						<p>Consulta y responde a las solicitudes de compra de JonathanGSM.</p>
					</div>
					<button type="button" class="boton-secundario" onclick={cargarDatos}>
						<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
							<polyline points="23 4 23 10 17 10" />
							<polyline points="1 20 1 14 7 14" />
							<path d="M3.51 9a9 9 0 0 1 14.85-3.36L23 10M1 14l4.64 4.36A9 9 0 0 0 20.49 15" />
						</svg>
						<span>Actualizar</span>
					</button>
				</div>

				{#if pedidos.length}
					<div class="lista-pedidos">
						{#each pedidos as pedido (pedido.id)}
							{@const entregaVinculada = entregaDePedido(pedido.id)}
							<article class="pedido-card">
								<div class="pedido-superior">
									<div>
										<span class="pedido-numero">{pedido.numero_pedido}</span>
										<h3>Pedido de JonathanGSM</h3>
										<span class="pedido-fecha">Recibido el {formatoFecha(pedido.created_at)}</span>
									</div>
									<div class="pedido-badges">
										<span
											class="estado"
											class:aprobado={pedido.estado === 'Aceptado' || pedido.estado === 'Completado'}
											class:rechazado={pedido.estado === 'Rechazado' || pedido.estado === 'Cancelado'}
										>
											<span class="punto-estado" aria-hidden="true"></span>
											{pedido.estado}
										</span>
										{#if entregaVinculada}
											<span class="estado entrega-badge" class:aprobado={entregaVinculada.estado === 'Entregado'}>
												Entrega: {entregaVinculada.estado}
											</span>
										{/if}
									</div>
								</div>

								<div class="detalles-pedido">
									<strong>Productos solicitados</strong>
									{#if detallesDePedido(pedido.id).length}
										<div class="detalles-lista">
											{#each detallesDePedido(pedido.id) as detalle (detalle.id)}
												<div class="detalle-linea">
													<span>{detalle.nombre_producto} <em>× {detalle.cantidad}</em></span>
													<strong>{formatoPrecio(detalle.subtotal)}</strong>
												</div>
											{/each}
										</div>
									{:else}
										<p class="sin-detalles">No hay detalles registrados para este pedido.</p>
									{/if}
								</div>

								{#if pedido.notas}
									<p class="notas-pedido"><strong>Nota del pedido:</strong> {pedido.notas}</p>
								{/if}

								<div class="pedido-pie">
									<div class="pedido-total">
										<span>Total estimado</span>
										<strong>{formatoPrecio(pedido.total)}</strong>
									</div>
									<div class="acciones">
										{#if pedido.estado === 'Pendiente'}
											<button
												type="button"
												class="boton-principal pequeno-boton"
												onclick={() => responderPedido(pedido, 'Aceptado')}
											>
												Aceptar pedido
											</button>
											<button
												type="button"
												class="boton-rechazar"
												onclick={() => responderPedido(pedido, 'Rechazado')}
											>
												Rechazar
											</button>
										{:else if pedido.estado === 'Aceptado' || pedido.estado === 'En proceso'}
											<button
												type="button"
												class="boton-secundario"
												onclick={() => abrirEntrega(pedido)}
											>
												Gestionar entrega
											</button>
										{:else}
											<span class="pedido-fecha">Sin acciones pendientes</span>
										{/if}
									</div>
								</div>
							</article>
						{/each}
					</div>
				{:else}
					<div class="vacio tarjeta-vacio">
						<div class="vacio-icono" aria-hidden="true">
							<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
								<path d="M9 5H7a2 2 0 0 0-2 2v12a2 2 0 0 0 2 2h10a2 2 0 0 0 2-2V7a2 2 0 0 0-2-2h-2" />
								<rect x="9" y="3" width="6" height="4" rx="1" />
							</svg>
						</div>
						<h3>No tienes pedidos todavía</h3>
						<p>Cuando JonathanGSM te envíe un pedido, aparecerá aquí.</p>
					</div>
				{/if}

			{:else if seccion === 'entregas'}
				<div class="seccion-cabecera">
					<div>
						<h2>Control de entregas</h2>
						<p>Registra el seguimiento y actualiza el estado de tus entregas.</p>
					</div>
					<button type="button" class="boton-secundario" onclick={cargarDatos}>
						<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
							<polyline points="23 4 23 10 17 10" />
							<polyline points="1 20 1 14 7 14" />
							<path d="M3.51 9a9 9 0 0 1 14.85-3.36L23 10M1 14l4.64 4.36A9 9 0 0 0 20.49 15" />
						</svg>
						<span>Actualizar</span>
					</button>
				</div>

				<div class="formulario-entrega">
					<div class="formulario-titulo">
						<div>
							<span class="etiqueta-form">SEGUIMIENTO LOGÍSTICO</span>
							<h3>Actualizar una entrega</h3>
							<p>Selecciona un pedido aceptado para registrar su código, estado y observaciones.</p>
						</div>
					</div>

					<div class="campo-grupo">
						<label for="pedido-entrega">Pedido</label>
						<select id="pedido-entrega" bind:value={formularioEntrega.pedido_id}>
							<option value="">Selecciona un pedido</option>
							{#each pedidos.filter((p) => ['Aceptado', 'En proceso', 'Completado'].includes(p.estado)) as pedido (pedido.id)}
								<option value={pedido.id}>{pedido.numero_pedido} — {pedido.estado}</option>
							{/each}
						</select>
					</div>

					<div class="campos-dos">
						<div class="campo-grupo">
							<label for="codigo">Código de seguimiento</label>
							<input
								id="codigo"
								bind:value={formularioEntrega.codigo_seguimiento}
								placeholder="Ej. ENV-2026-001"
							/>
						</div>
						<div class="campo-grupo">
							<label for="estado-entrega">Estado de la entrega</label>
							<select id="estado-entrega" bind:value={formularioEntrega.estado}>
								<option value="Pendiente">Pendiente</option>
								<option value="En camino">En camino</option>
								<option value="Entregado">Entregado</option>
							</select>
						</div>
					</div>

					<div class="campo-grupo">
						<label for="observaciones">Observaciones</label>
						<textarea
							id="observaciones"
							bind:value={formularioEntrega.observaciones}
							rows="3"
							placeholder="Información adicional sobre la entrega..."
						></textarea>
					</div>

					<div class="formulario-pie">
						<button
							type="button"
							class="boton-principal"
							onclick={guardarEntrega}
							disabled={guardando || !formularioEntrega.pedido_id}
						>
							{guardando ? 'Guardando...' : 'Guardar información de entrega'}
						</button>
					</div>
				</div>

				<div class="seccion-cabecera historial-cabecera">
					<div>
						<h2>Historial de entregas</h2>
						<p>Consulta el estado de tus entregas anteriores y fechas registradas.</p>
					</div>
				</div>

				<div class="tabla-contenedor">
					{#if entregas.length}
						<table>
							<thead>
								<tr>
									<th>Pedido</th>
									<th>Seguimiento</th>
									<th>Estado</th>
									<th>Fecha de envío</th>
									<th>Fecha de entrega</th>
								</tr>
							</thead>
							<tbody>
								{#each entregas as entrega (entrega.id)}
									{@const pedidoAsociado = pedidos.find((p) => p.id === entrega.pedido_id)}
									<tr>
										<td class="celda-principal">
											<strong>{pedidoAsociado?.numero_pedido || 'Pedido'}</strong>
											{#if entrega.observaciones}
												<small>{entrega.observaciones}</small>
											{/if}
										</td>
										<td>
											<span class="codigo-seguimiento">{entrega.codigo_seguimiento || 'Sin código'}</span>
										</td>
										<td>
											<span class="estado" class:aprobado={entrega.estado === 'Entregado'}>
												<span class="punto-estado" aria-hidden="true"></span>
												{entrega.estado}
											</span>
										</td>
										<td>{formatoFecha(entrega.fecha_envio)}</td>
										<td>{formatoFecha(entrega.fecha_entrega)}</td>
									</tr>
								{/each}
							</tbody>
						</table>
					{:else}
						<div class="vacio compacto">
							<h3>No hay entregas registradas</h3>
							<p>Las entregas que registres aparecerán en este historial.</p>
						</div>
					{/if}
				</div>
			{/if}

			<footer class="pie-pagina">
				<span>© {new Date().getFullYear()} JonathanGSM</span>
				<span>Portal seguro para proveedores</span>
			</footer>
		</main>
	</div>

	{#if mostrarFormulario}
		<div
			class="modal-fondo"
			role="presentation"
			onclick={(e) => e.target === e.currentTarget && cerrarFormulario()}
		>
			<section class="modal" role="dialog" aria-modal="true" aria-labelledby="titulo-modal">
				<div class="modal-cabecera">
					<div>
						<span class="etiqueta-modal">CATÁLOGO DE PROVEEDOR</span>
						<h2 id="titulo-modal">{productoEditando ? 'Editar producto' : 'Nuevo producto'}</h2>
					</div>
					<button type="button" class="cerrar-modal" onclick={cerrarFormulario} aria-label="Cerrar modal">
						<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
							<line x1="18" y1="6" x2="6" y2="18" />
							<line x1="6" y1="6" x2="18" y2="18" />
						</svg>
					</button>
				</div>

				<div class="formulario-producto">
					<div class="campo-grupo">
						<label for="nombre-producto">Nombre del producto *</label>
						<input
							id="nombre-producto"
							bind:value={formularioProducto.nombre}
							placeholder="Ej. Pantalla Samsung A15"
						/>
					</div>

					<div class="campo-grupo">
						<label for="categoria-producto">Categoría</label>
						<input
							id="categoria-producto"
							bind:value={formularioProducto.categoria}
							placeholder="Ej. Repuestos, accesorios, papelería"
						/>
					</div>

					<div class="campo-grupo">
						<label for="descripcion-producto">Descripción</label>
						<textarea
							id="descripcion-producto"
							bind:value={formularioProducto.descripcion}
							rows="3"
							placeholder="Describe brevemente el producto..."
						></textarea>
					</div>

					<div class="campos-dos">
						<div class="campo-grupo">
							<label for="precio-producto">Precio (RD$) *</label>
							<input
								id="precio-producto"
								type="number"
								min="0"
								step="0.01"
								bind:value={formularioProducto.precio}
								placeholder="0.00"
							/>
						</div>
						<div class="campo-grupo">
							<label for="stock-producto">Cantidad disponible *</label>
							<input
								id="stock-producto"
								type="number"
								min="0"
								step="1"
								bind:value={formularioProducto.stock}
								placeholder="0"
							/>
						</div>
					</div>

					<p class="nota-modal">
						Al registrar un producto nuevo, quedará pendiente hasta que el administrador lo revise.
					</p>

					<div class="modal-acciones">
						<button type="button" class="boton-secundario" onclick={cerrarFormulario}>
							Cancelar
						</button>
						<button type="button" class="boton-principal" onclick={guardarProducto} disabled={guardando}>
							{guardando ? 'Guardando...' : productoEditando ? 'Guardar cambios' : 'Registrar producto'}
						</button>
					</div>
				</div>
			</section>
		</div>
	{/if}
{:else}
	<div class="pantalla-carga">
		<div class="loader-box">
			<p>No se pudo cargar tu cuenta. <a href="/extranet">Volver al acceso</a></p>
		</div>
	</div>
{/if}

<style>
	:global(*) {
		box-sizing: border-box;
	}

	:global(body) {
		margin: 0;
		background: #f4f7fb;
		color: #0f172a;
		font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
		-webkit-font-smoothing: antialiased;
	}

	:global(button),
	:global(input),
	:global(select),
	:global(textarea) {
		font: inherit;
	}

	/* Pantalla de carga */
	.pantalla-carga {
		min-height: 100vh;
		display: flex;
		align-items: center;
		justify-content: center;
		padding: 24px;
		background: radial-gradient(circle at 50% 20%, rgba(29, 78, 216, 0.14), transparent 55%), #0b1324;
		color: #e2e8f0;
	}

	.loader-box {
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 12px;
		padding: 36px 32px;
		border-radius: 16px;
		background: #101a2e;
		border: 1px solid rgba(148, 163, 184, 0.18);
		box-shadow: 0 24px 60px rgba(0, 0, 0, 0.35);
		text-align: center;
	}

	.loader {
		width: 36px;
		height: 36px;
		border: 3px solid rgba(59, 130, 246, 0.22);
		border-top-color: #3b82f6;
		border-radius: 50%;
		animation: girar 0.8s linear infinite;
	}

	.loader-kicker {
		font-size: 10px;
		font-weight: 700;
		letter-spacing: 1.8px;
		color: #60a5fa;
	}

	.loader-box p {
		margin: 0;
		font-size: 14px;
		color: #cbd5e1;
	}

	.loader-box a {
		color: #60a5fa;
		font-weight: 600;
		text-decoration: none;
	}

	.loader-box a:hover {
		text-decoration: underline;
	}

	@keyframes girar {
		to {
			transform: rotate(360deg);
		}
	}

	@keyframes aparicionSuave {
		from {
			opacity: 0;
			transform: translateY(6px);
		}
		to {
			opacity: 1;
			transform: translateY(0);
		}
	}

	/* Estructura del portal */
	.portal {
		min-height: 100vh;
		display: flex;
		background: #f4f7fb;
	}

	.sidebar-backdrop {
		display: none;
	}

	.sidebar {
		width: 268px;
		flex-shrink: 0;
		background: linear-gradient(180deg, #0d1628 0%, #09101d 100%);
		color: #e2e8f0;
		padding: 24px 16px 20px;
		display: flex;
		flex-direction: column;
		border-right: 1px solid rgba(148, 163, 184, 0.12);
		position: sticky;
		top: 0;
		height: 100vh;
		overflow-y: auto;
		z-index: 40;
	}

	.marca {
		display: flex;
		align-items: center;
		gap: 12px;
		padding: 2px 8px 24px;
	}

	.marca-icono {
		width: 40px;
		height: 40px;
		border-radius: 11px;
		background: linear-gradient(135deg, #2563eb 0%, #1d4ed8 100%);
		color: #ffffff;
		display: grid;
		place-items: center;
		flex-shrink: 0;
		box-shadow: 0 8px 20px rgba(37, 99, 235, 0.35);
	}

	.marca-icono svg {
		width: 20px;
		height: 20px;
	}

	.marca strong {
		display: block;
		color: #ffffff;
		font-size: 15px;
		font-weight: 700;
		letter-spacing: -0.02em;
	}

	.marca span {
		display: block;
		margin-top: 3px;
		color: #94a3b8;
		font-size: 9.5px;
		font-weight: 700;
		letter-spacing: 1.2px;
	}

	.cerrar-sidebar-movil {
		display: none;
		margin-left: auto;
		width: 34px;
		height: 34px;
		border-radius: 8px;
		border: 1px solid rgba(148, 163, 184, 0.2);
		background: rgba(255, 255, 255, 0.04);
		color: #cbd5e1;
		place-items: center;
		cursor: pointer;
	}

	.cerrar-sidebar-movil svg {
		width: 17px;
		height: 17px;
	}

	.perfil-mini {
		display: flex;
		align-items: center;
		gap: 11px;
		padding: 14px 10px;
		border-top: 1px solid rgba(148, 163, 184, 0.14);
		border-bottom: 1px solid rgba(148, 163, 184, 0.14);
		margin-bottom: 22px;
		background: rgba(255, 255, 255, 0.02);
		border-radius: 10px;
	}

	.avatar {
		width: 38px;
		height: 38px;
		border-radius: 10px;
		background: rgba(37, 99, 235, 0.22);
		border: 1px solid rgba(96, 165, 250, 0.35);
		color: #93c5fd;
		display: grid;
		place-items: center;
		font-weight: 700;
		font-size: 14px;
		flex-shrink: 0;
	}

	.perfil-texto {
		min-width: 0;
	}

	.perfil-texto strong {
		display: block;
		color: #ffffff;
		font-size: 12.5px;
		font-weight: 600;
		white-space: nowrap;
		overflow: hidden;
		text-overflow: ellipsis;
	}

	.perfil-texto span {
		display: block;
		margin-top: 2px;
		color: #94a3b8;
		font-size: 11px;
	}

	.nav-titulo {
		color: #64748b;
		font-size: 10px;
		font-weight: 700;
		letter-spacing: 1.3px;
		padding: 0 10px 10px;
	}

	nav {
		display: grid;
		gap: 5px;
	}

	nav button {
		width: 100%;
		border: 1px solid transparent;
		color: #94a3b8;
		background: transparent;
		border-radius: 10px;
		padding: 11px 12px;
		text-align: left;
		display: flex;
		align-items: center;
		gap: 11px;
		cursor: pointer;
		font-size: 13px;
		font-weight: 500;
		transition: background-color 0.18s ease, color 0.18s ease, border-color 0.18s ease;
	}

	nav button:hover {
		background: rgba(255, 255, 255, 0.05);
		color: #f8fafc;
	}

	nav button.activo {
		background: rgba(37, 99, 235, 0.18);
		border-color: rgba(96, 165, 250, 0.3);
		color: #ffffff;
		font-weight: 600;
	}

	nav button.activo .nav-icono {
		color: #60a5fa;
	}

	.nav-icono {
		width: 18px;
		height: 18px;
		display: grid;
		place-items: center;
		flex-shrink: 0;
		color: #94a3b8;
		transition: color 0.18s ease;
	}

	.nav-icono svg {
		width: 17px;
		height: 17px;
	}

	.nav-texto {
		flex: 1;
	}

	.nav-flecha {
		width: 15px;
		height: 15px;
		color: #60a5fa;
		flex-shrink: 0;
	}

	.contador {
		margin-left: auto;
		background: #2563eb;
		color: #ffffff;
		border-radius: 999px;
		padding: 2px 8px;
		font-size: 11px;
		font-weight: 700;
		line-height: 1.3;
	}

	.contador.neutro {
		background: rgba(148, 163, 184, 0.2);
		color: #e2e8f0;
	}

	.sidebar-inferior {
		margin-top: auto;
		padding-top: 20px;
	}

	.ayuda {
		padding: 15px;
		background: rgba(15, 25, 45, 0.85);
		border: 1px solid rgba(148, 163, 184, 0.16);
		border-radius: 12px;
	}

	.ayuda-cabecera {
		display: flex;
		align-items: center;
		gap: 7px;
		margin-bottom: 6px;
	}

	.ayuda-cabecera svg {
		width: 15px;
		height: 15px;
		color: #60a5fa;
		flex-shrink: 0;
	}

	.ayuda strong {
		color: #f8fafc;
		font-size: 12px;
		font-weight: 600;
	}

	.ayuda p {
		color: #94a3b8;
		font-size: 11.5px;
		line-height: 1.5;
		margin: 0 0 10px;
	}

	.ayuda a {
		display: inline-flex;
		align-items: center;
		gap: 5px;
		color: #60a5fa;
		font-size: 11.5px;
		text-decoration: none;
		font-weight: 600;
		transition: color 0.18s ease;
	}

	.ayuda a:hover {
		color: #93c5fd;
	}

	.ayuda a svg {
		width: 13px;
		height: 13px;
	}

	.cerrar-sesion {
		width: 100%;
		margin-top: 12px;
		padding: 11px 12px;
		border: 1px solid transparent;
		border-radius: 10px;
		background: transparent;
		color: #cbd5e1;
		text-align: left;
		cursor: pointer;
		font-size: 12.5px;
		font-weight: 500;
		display: flex;
		align-items: center;
		gap: 10px;
		transition: background-color 0.18s ease, color 0.18s ease, border-color 0.18s ease;
	}

	.cerrar-sesion svg {
		width: 16px;
		height: 16px;
		color: #94a3b8;
	}

	.cerrar-sesion:hover {
		background: rgba(239, 68, 68, 0.12);
		border-color: rgba(248, 113, 113, 0.25);
		color: #fca5a5;
	}

	.cerrar-sesion:hover svg {
		color: #fca5a5;
	}

	/* Contenido principal */
	.contenido {
		min-width: 0;
		flex: 1;
		padding: 28px 36px 32px;
		max-width: 1480px;
		margin: 0 auto;
		display: flex;
		flex-direction: column;
	}

	.barra-superior {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 18px;
		padding-bottom: 20px;
		border-bottom: 1px solid #e2e8f0;
	}

	.barra-izquierda {
		display: flex;
		align-items: center;
		gap: 14px;
	}

	.boton-menu-movil {
		display: none;
		width: 40px;
		height: 40px;
		border-radius: 10px;
		border: 1px solid #cbd5e1;
		background: #ffffff;
		color: #0f172a;
		place-items: center;
		cursor: pointer;
		flex-shrink: 0;
	}

	.boton-menu-movil svg {
		width: 20px;
		height: 20px;
	}

	.ubicacion {
		font-size: 10.5px;
		color: #64748b;
		letter-spacing: 1.2px;
		font-weight: 700;
		display: block;
	}

	h1 {
		font-size: 24px;
		font-weight: 700;
		margin: 4px 0 0;
		letter-spacing: -0.025em;
		color: #0f172a;
	}

	.usuario-superior {
		display: flex;
		align-items: center;
		gap: 14px;
	}

	.estado-cuenta {
		display: inline-flex;
		align-items: center;
		gap: 6px;
		padding: 5px 10px;
		border-radius: 999px;
		background: #ecfdf5;
		border: 1px solid #a7f3d0;
		font-size: 11.5px;
		font-weight: 600;
		color: #047857;
		white-space: nowrap;
	}

	.estado-cuenta i {
		display: inline-block;
		width: 7px;
		height: 7px;
		border-radius: 50%;
		background: #10b981;
	}

	.usuario-meta-texto {
		text-align: right;
	}

	.usuario-meta-texto strong {
		display: block;
		font-size: 12.5px;
		font-weight: 600;
		color: #0f172a;
	}

	.usuario-meta-texto span {
		display: block;
		font-size: 11px;
		color: #64748b;
	}

	.avatar.pequeno {
		width: 36px;
		height: 36px;
		font-size: 13px;
		background: #eff6ff;
		border-color: #bfdbfe;
		color: #1d4ed8;
	}

	/* Mensajes de notificación */
	.mensaje {
		margin-top: 18px;
		padding: 13px 16px;
		border-radius: 10px;
		background: #ecfdf5;
		border: 1px solid #a7f3d0;
		color: #065f46;
		font-size: 13px;
		font-weight: 500;
		display: flex;
		align-items: center;
		gap: 10px;
		animation: aparicionSuave 0.22s ease;
	}

	.mensaje svg {
		width: 18px;
		height: 18px;
		flex-shrink: 0;
	}

	.mensaje.mensaje-error {
		background: #fef2f2;
		border-color: #fecaca;
		color: #991b1b;
	}

	/* Banner de bienvenida */
	.bienvenida {
		margin: 22px 0 20px;
		background: linear-gradient(120deg, #0f1f3d 0%, #163263 58%, #1d4ed8 100%);
		border-radius: 14px;
		padding: 24px 28px;
		color: #ffffff;
		display: flex;
		justify-content: space-between;
		align-items: center;
		gap: 24px;
		box-shadow: 0 12px 30px rgba(15, 31, 61, 0.16);
		border: 1px solid rgba(147, 197, 253, 0.18);
	}

	.etiqueta {
		font-size: 10px;
		color: #93c5fd;
		letter-spacing: 1.4px;
		font-weight: 700;
		display: block;
	}

	.bienvenida h2 {
		font-size: 22px;
		font-weight: 700;
		margin: 6px 0 6px;
		letter-spacing: -0.02em;
		color: #ffffff;
	}

	.bienvenida p {
		color: #dbeafe;
		font-size: 13px;
		line-height: 1.5;
		margin: 0;
		max-width: 640px;
	}

	.bienvenida-meta {
		text-align: right;
		flex-shrink: 0;
		padding: 10px 14px;
		border-radius: 10px;
		background: rgba(255, 255, 255, 0.08);
		border: 1px solid rgba(255, 255, 255, 0.14);
	}

	.fecha-etiqueta {
		display: block;
		font-size: 9.5px;
		font-weight: 700;
		letter-spacing: 1.1px;
		color: #bfdbfe;
	}

	.fecha-hoy {
		color: #ffffff;
		font-size: 13px;
		font-weight: 600;
		margin-top: 2px;
		white-space: nowrap;
	}

	/* Tarjetas de resumen */
	.resumen {
		display: grid;
		grid-template-columns: repeat(4, minmax(0, 1fr));
		gap: 16px;
		margin-bottom: 28px;
	}

	.resumen-card {
		background: #ffffff;
		border: 1px solid #e2e8f0;
		border-radius: 12px;
		padding: 18px;
		display: flex;
		align-items: center;
		gap: 14px;
		box-shadow: 0 1px 3px rgba(15, 23, 42, 0.04);
		transition: border-color 0.2s ease, transform 0.2s ease, box-shadow 0.2s ease;
	}

	.resumen-card:hover {
		border-color: #cbd5e1;
		transform: translateY(-2px);
		box-shadow: 0 8px 20px rgba(15, 23, 42, 0.06);
	}

	.resumen-icono {
		width: 42px;
		height: 42px;
		display: grid;
		place-items: center;
		border-radius: 10px;
		flex-shrink: 0;
	}

	.resumen-icono svg {
		width: 20px;
		height: 20px;
	}

	.resumen-icono.azul {
		color: #1d4ed8;
		background: #eff6ff;
	}

	.resumen-icono.verde {
		color: #047857;
		background: #ecfdf5;
	}

	.resumen-icono.naranja {
		color: #b45309;
		background: #fffbeb;
	}

	.resumen-icono.morado {
		color: #5b21b6;
		background: #f5f3ff;
	}

	.resumen-card span:not(.resumen-icono) {
		display: block;
		color: #64748b;
		font-size: 11.5px;
		font-weight: 500;
	}

	.resumen-card strong {
		display: block;
		color: #0f172a;
		font-size: 22px;
		font-weight: 700;
		margin-top: 3px;
		letter-spacing: -0.02em;
	}

	/* Cabeceras de sección y botones */
	.seccion-cabecera {
		display: flex;
		justify-content: space-between;
		align-items: center;
		gap: 16px;
		margin: 0 0 16px;
	}

	.seccion-cabecera h2 {
		font-size: 17px;
		font-weight: 700;
		margin: 0 0 4px;
		color: #0f172a;
		letter-spacing: -0.015em;
	}

	.seccion-cabecera p {
		color: #64748b;
		font-size: 12.5px;
		margin: 0;
	}

	.historial-cabecera {
		margin-top: 30px;
	}

	.boton-principal,
	.boton-secundario,
	.boton-rechazar {
		border: 0;
		border-radius: 9px;
		padding: 10px 15px;
		font-size: 12.5px;
		font-weight: 600;
		cursor: pointer;
		display: inline-flex;
		align-items: center;
		justify-content: center;
		gap: 7px;
		transition: background-color 0.18s ease, border-color 0.18s ease, transform 0.15s ease, box-shadow 0.18s ease;
	}

	.boton-principal svg,
	.boton-secundario svg {
		width: 15px;
		height: 15px;
		flex-shrink: 0;
	}

	.boton-principal {
		background: #1d4ed8;
		color: #ffffff;
		box-shadow: 0 4px 12px rgba(29, 78, 216, 0.22);
	}

	.boton-principal:hover:not(:disabled) {
		background: #1e40af;
		transform: translateY(-1px);
	}

	.boton-principal:disabled {
		opacity: 0.55;
		cursor: not-allowed;
		box-shadow: none;
	}

	.boton-secundario {
		background: #ffffff;
		border: 1px solid #cbd5e1;
		color: #334155;
	}

	.boton-secundario:hover {
		background: #f8fafc;
		border-color: #94a3b8;
		color: #0f172a;
	}

	.boton-rechazar {
		background: #fef2f2;
		border: 1px solid #fecaca;
		color: #b91c1c;
	}

	.boton-rechazar:hover {
		background: #fee2e2;
		border-color: #fca5a5;
	}

	.pequeno-boton {
		padding: 8px 13px;
		font-size: 12px;
	}

	/* Aviso informativo */
	.aviso {
		display: flex;
		align-items: flex-start;
		gap: 11px;
		padding: 14px 16px;
		border: 1px solid #bfdbfe;
		border-left: 4px solid #2563eb;
		background: #eff6ff;
		border-radius: 10px;
		margin-bottom: 18px;
	}

	.aviso svg {
		width: 18px;
		height: 18px;
		color: #1d4ed8;
		flex-shrink: 0;
		margin-top: 1px;
	}

	.aviso strong {
		display: block;
		font-size: 12.5px;
		font-weight: 600;
		color: #1e3a8a;
	}

	.aviso p {
		color: #1e40af;
		font-size: 12px;
		margin: 3px 0 0;
		line-height: 1.45;
	}

	/* Tablas */
	.tabla-contenedor {
		background: #ffffff;
		border: 1px solid #e2e8f0;
		border-radius: 12px;
		overflow-x: auto;
		box-shadow: 0 1px 3px rgba(15, 23, 42, 0.04);
		animation: aparicionSuave 0.22s ease;
	}

	table {
		width: 100%;
		border-collapse: collapse;
		min-width: 720px;
	}

	th {
		text-align: left;
		padding: 12px 16px;
		color: #64748b;
		font-size: 11px;
		font-weight: 700;
		text-transform: uppercase;
		letter-spacing: 0.05em;
		background: #f8fafc;
		border-bottom: 1px solid #e2e8f0;
	}

	td {
		padding: 14px 16px;
		color: #475569;
		font-size: 12.5px;
		border-bottom: 1px solid #f1f5f9;
		vertical-align: middle;
	}

	tbody tr {
		transition: background-color 0.15s ease;
	}

	tbody tr:hover {
		background: #f8fafc;
	}

	tbody tr:last-child td {
		border-bottom: 0;
	}

	.celda-principal strong {
		color: #0f172a;
		font-size: 13px;
		font-weight: 600;
		display: block;
	}

	.celda-principal small {
		display: block;
		color: #64748b;
		font-size: 11.5px;
		margin-top: 3px;
		max-width: 260px;
		overflow: hidden;
		text-overflow: ellipsis;
		white-space: nowrap;
	}

	.categoria-pill {
		display: inline-block;
		padding: 4px 9px;
		border-radius: 6px;
		background: #f1f5f9;
		color: #334155;
		font-size: 11.5px;
		font-weight: 500;
	}

	.precio-celda {
		font-weight: 600;
		color: #0f172a;
		white-space: nowrap;
	}

	.stock-celda {
		font-weight: 600;
		color: #1e293b;
		white-space: nowrap;
	}

	.codigo-seguimiento {
		font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
		font-size: 11.5px;
		padding: 3px 7px;
		border-radius: 6px;
		background: #f1f5f9;
		color: #0f172a;
	}

	/* Badges de estado */
	.estado {
		display: inline-flex;
		align-items: center;
		gap: 6px;
		border-radius: 999px;
		background: #fef3c7;
		border: 1px solid #fde68a;
		color: #92400e;
		padding: 4px 10px;
		font-size: 11.5px;
		font-weight: 600;
		white-space: nowrap;
	}

	.punto-estado {
		width: 6px;
		height: 6px;
		border-radius: 50%;
		background: currentColor;
	}

	.estado.aprobado {
		background: #ecfdf5;
		border-color: #a7f3d0;
		color: #065f46;
	}

	.estado.rechazado {
		background: #fef2f2;
		border-color: #fecaca;
		color: #991b1b;
	}

	.estado.entrega-badge {
		background: #eff6ff;
		border-color: #bfdbfe;
		color: #1e40af;
	}

	.estado.entrega-badge.aprobado {
		background: #ecfdf5;
		border-color: #a7f3d0;
		color: #065f46;
	}

	/* Acciones en tabla / tarjetas */
	.acciones {
		display: flex;
		align-items: center;
		gap: 8px;
		flex-wrap: wrap;
	}

	.accion {
		border: 1px solid #bfdbfe;
		background: #eff6ff;
		color: #1d4ed8;
		padding: 6px 11px;
		border-radius: 7px;
		font-size: 11.5px;
		font-weight: 600;
		cursor: pointer;
		transition: background-color 0.15s ease, color 0.15s ease;
	}

	.accion:hover {
		background: #dbeafe;
		color: #1e40af;
	}

	.accion.eliminar {
		border-color: #fecaca;
		background: #fef2f2;
		color: #b91c1c;
	}

	.accion.eliminar:hover {
		background: #fee2e2;
		color: #991b1b;
	}

	/* Estado vacío */
	.vacio {
		text-align: center;
		padding: 52px 24px;
	}

	.vacio.tarjeta-vacio {
		background: #ffffff;
		border: 1px solid #e2e8f0;
		border-radius: 12px;
	}

	.vacio-icono {
		width: 52px;
		height: 52px;
		margin: 0 auto 14px;
		border-radius: 12px;
		background: #eff6ff;
		border: 1px solid #dbeafe;
		color: #2563eb;
		display: grid;
		place-items: center;
	}

	.vacio-icono svg {
		width: 24px;
		height: 24px;
	}

	.vacio h3 {
		color: #0f172a;
		font-size: 15px;
		font-weight: 600;
		margin: 0 0 6px;
	}

	.vacio p {
		color: #64748b;
		font-size: 12.5px;
		margin: 0 0 18px;
	}

	.vacio.compacto {
		padding: 32px 18px;
	}

	.vacio.compacto p {
		margin-bottom: 0;
	}

	/* Pedidos */
	.lista-pedidos {
		display: grid;
		gap: 14px;
		animation: aparicionSuave 0.22s ease;
	}

	.pedido-card {
		background: #ffffff;
		border: 1px solid #e2e8f0;
		border-radius: 12px;
		padding: 20px 22px;
		box-shadow: 0 1px 3px rgba(15, 23, 42, 0.04);
		transition: border-color 0.18s ease, box-shadow 0.18s ease;
	}

	.pedido-card:hover {
		border-color: #cbd5e1;
		box-shadow: 0 6px 18px rgba(15, 23, 42, 0.06);
	}

	.pedido-superior {
		display: flex;
		align-items: flex-start;
		justify-content: space-between;
		gap: 16px;
		padding-bottom: 14px;
		border-bottom: 1px solid #f1f5f9;
	}

	.pedido-numero {
		display: inline-block;
		font-size: 11px;
		font-weight: 700;
		color: #1d4ed8;
		background: #eff6ff;
		border: 1px solid #dbeafe;
		padding: 2px 8px;
		border-radius: 6px;
		letter-spacing: 0.03em;
	}

	.pedido-superior h3 {
		margin: 6px 0 3px;
		font-size: 15px;
		font-weight: 700;
		color: #0f172a;
	}

	.pedido-fecha {
		font-size: 12px;
		color: #64748b;
	}

	.pedido-badges {
		display: flex;
		align-items: center;
		gap: 8px;
		flex-wrap: wrap;
	}

	.detalles-pedido {
		margin-top: 14px;
		padding: 13px 15px;
		border-radius: 10px;
		background: #f8fafc;
		border: 1px solid #e2e8f0;
	}

	.detalles-pedido > strong {
		display: block;
		font-size: 11.5px;
		font-weight: 700;
		text-transform: uppercase;
		letter-spacing: 0.04em;
		color: #475569;
		margin-bottom: 8px;
	}

	.detalles-lista {
		display: grid;
		gap: 6px;
	}

	.detalle-linea {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 12px;
		font-size: 12.5px;
		color: #334155;
	}

	.detalle-linea em {
		font-style: normal;
		color: #64748b;
		font-weight: 600;
	}

	.detalle-linea strong {
		color: #0f172a;
		font-weight: 600;
	}

	.sin-detalles {
		margin: 0;
		font-size: 12px;
		color: #64748b;
	}

	.notas-pedido {
		margin: 12px 0 0;
		padding: 10px 12px;
		border-radius: 8px;
		background: #fffbeb;
		border: 1px solid #fde68a;
		color: #78350f;
		font-size: 12px;
	}

	.pedido-pie {
		margin-top: 16px;
		padding-top: 14px;
		border-top: 1px solid #f1f5f9;
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 16px;
		flex-wrap: wrap;
	}

	.pedido-total span {
		display: block;
		font-size: 11px;
		color: #64748b;
	}

	.pedido-total strong {
		font-size: 16px;
		font-weight: 700;
		color: #0f172a;
	}

	/* Formulario de entrega */
	.formulario-entrega {
		background: #ffffff;
		border: 1px solid #e2e8f0;
		border-radius: 12px;
		padding: 22px 24px;
		box-shadow: 0 1px 3px rgba(15, 23, 42, 0.04);
		animation: aparicionSuave 0.22s ease;
	}

	.formulario-titulo {
		padding-bottom: 14px;
		margin-bottom: 18px;
		border-bottom: 1px solid #f1f5f9;
	}

	.etiqueta-form {
		display: block;
		font-size: 10px;
		font-weight: 700;
		letter-spacing: 1.2px;
		color: #1d4ed8;
		margin-bottom: 4px;
	}

	.formulario-titulo h3 {
		margin: 0 0 4px;
		font-size: 15.5px;
		font-weight: 700;
		color: #0f172a;
	}

	.formulario-titulo p {
		margin: 0;
		font-size: 12.5px;
		color: #64748b;
	}

	.campo-grupo {
		display: flex;
		flex-direction: column;
		gap: 6px;
		margin-bottom: 15px;
	}

	.campo-grupo label {
		font-size: 12.5px;
		font-weight: 600;
		color: #1e293b;
	}

	.campo-grupo input,
	.campo-grupo select,
	.campo-grupo textarea {
		width: 100%;
		padding: 10px 12px;
		border-radius: 9px;
		border: 1px solid #cbd5e1;
		background: #ffffff;
		color: #0f172a;
		font-size: 13px;
		outline: none;
		transition: border-color 0.18s ease, box-shadow 0.18s ease;
	}

	.campo-grupo input:focus,
	.campo-grupo select:focus,
	.campo-grupo textarea:focus {
		border-color: #2563eb;
		box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.14);
	}

	.campo-grupo textarea {
		resize: vertical;
		min-height: 76px;
	}

	.campos-dos {
		display: grid;
		grid-template-columns: repeat(2, minmax(0, 1fr));
		gap: 14px;
	}

	.formulario-pie {
		display: flex;
		justify-content: flex-end;
		padding-top: 4px;
	}

	/* Modal */
	.modal-fondo {
		position: fixed;
		inset: 0;
		background: rgba(15, 23, 42, 0.62);
		backdrop-filter: blur(3px);
		display: flex;
		align-items: center;
		justify-content: center;
		padding: 20px;
		z-index: 100;
		animation: aparicionSuave 0.16s ease;
	}

	.modal {
		width: 100%;
		max-width: 540px;
		max-height: calc(100vh - 40px);
		overflow-y: auto;
		background: #ffffff;
		border: 1px solid #e2e8f0;
		border-radius: 16px;
		padding: 24px 26px;
		box-shadow: 0 24px 60px rgba(15, 23, 42, 0.28);
	}

	.modal-cabecera {
		display: flex;
		align-items: flex-start;
		justify-content: space-between;
		gap: 14px;
		padding-bottom: 14px;
		margin-bottom: 18px;
		border-bottom: 1px solid #e2e8f0;
	}

	.etiqueta-modal {
		display: block;
		font-size: 10px;
		font-weight: 700;
		letter-spacing: 1.2px;
		color: #1d4ed8;
		margin-bottom: 4px;
	}

	.modal-cabecera h2 {
		margin: 0;
		font-size: 18px;
		font-weight: 700;
		color: #0f172a;
	}

	.cerrar-modal {
		width: 34px;
		height: 34px;
		border-radius: 8px;
		border: 1px solid #e2e8f0;
		background: #f8fafc;
		color: #475569;
		display: grid;
		place-items: center;
		cursor: pointer;
		flex-shrink: 0;
		transition: background-color 0.15s ease, color 0.15s ease;
	}

	.cerrar-modal:hover {
		background: #fee2e2;
		color: #b91c1c;
	}

	.cerrar-modal svg {
		width: 17px;
		height: 17px;
	}

	.nota-modal {
		margin: 2px 0 18px;
		padding: 10px 12px;
		border-radius: 8px;
		background: #f8fafc;
		border: 1px solid #e2e8f0;
		color: #475569;
		font-size: 12px;
		line-height: 1.5;
	}

	.modal-acciones {
		display: flex;
		justify-content: flex-end;
		gap: 10px;
	}

	/* Pie de página */
	.pie-pagina {
		margin-top: auto;
		padding-top: 28px;
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 12px;
		font-size: 11.5px;
		color: #64748b;
	}

	/* Responsive: Tablet y Móvil */
	@media (max-width: 1080px) {
		.resumen {
			grid-template-columns: repeat(2, minmax(0, 1fr));
		}

		.contenido {
			padding: 24px 24px 28px;
		}
	}

	@media (max-width: 860px) {
		.sidebar-backdrop {
			display: block;
			position: fixed;
			inset: 0;
			background: rgba(15, 23, 42, 0.55);
			backdrop-filter: blur(2px);
			z-index: 45;
		}

		.sidebar {
			position: fixed;
			left: 0;
			top: 0;
			bottom: 0;
			transform: translateX(-100%);
			transition: transform 0.24s ease;
			z-index: 50;
		}

		.sidebar.abierta {
			transform: translateX(0);
		}

		.cerrar-sidebar-movil {
			display: grid;
		}

		.boton-menu-movil {
			display: grid;
		}

		.usuario-meta-texto {
			display: none;
		}
	}

	@media (max-width: 640px) {
		.contenido {
			padding: 18px 16px 24px;
		}

		.barra-superior {
			align-items: flex-start;
		}

		.estado-cuenta {
			display: none;
		}

		.bienvenida {
			flex-direction: column;
			align-items: flex-start;
			padding: 20px;
		}

		.bienvenida-meta {
			text-align: left;
			width: 100%;
		}

		.resumen {
			grid-template-columns: 1fr;
			gap: 12px;
		}

		.seccion-cabecera {
			flex-direction: column;
			align-items: flex-start;
		}

		.seccion-cabecera .boton-principal,
		.seccion-cabecera .boton-secundario {
			width: 100%;
		}

		.campos-dos {
			grid-template-columns: 1fr;
			gap: 0;
		}

		.pedido-superior {
			flex-direction: column;
		}

		.pedido-pie {
			flex-direction: column;
			align-items: stretch;
		}

		.pedido-pie .acciones {
			justify-content: stretch;
		}

		.pedido-pie .acciones > button {
			flex: 1;
		}

		.formulario-pie .boton-principal {
			width: 100%;
		}

		.modal {
			padding: 20px 18px;
		}

		.modal-acciones {
			flex-direction: column-reverse;
		}

		.pie-pagina {
			flex-direction: column;
			align-items: flex-start;
		}
	}
</style>