
<script>
  import { onMount } from 'svelte';
  import { goto } from '$app/navigation';
  import { supabase } from '#lib/supabase.js';

  let productos = $state([]);
  let cargando = $state(true);
  let guardando = $state(false);
  let error = $state('');
  let mensaje = $state('');

  let busqueda = $state('');
  let filtroCategoria = $state('Todas');
  let filtroEstado = $state('Todos');

  let modalAbierto = $state(false);
  let productoEditando = $state(null);

  const categorias = [
    'Celulares',
    'Accesorios',
    'Papelería',
    'Otros'
  ];

  let formulario = $state({
    nombre: '',
    descripcion: '',
    categoria: 'Celulares',
    precio: '',
    stock: 0,
    imagen_url: ''
  });

  let productosFiltrados = $derived(
    productos.filter((producto) => {
      const texto = busqueda.toLowerCase();

      const coincideBusqueda =
        producto.nombre.toLowerCase().includes(texto) ||
        (producto.descripcion || '').toLowerCase().includes(texto);

      const coincideCategoria =
        filtroCategoria === 'Todas' ||
        producto.categoria === filtroCategoria;

      const estado = Number(producto.stock) > 0
        ? 'Disponible'
        : 'Agotado';

      const coincideEstado =
        filtroEstado === 'Todos' || estado === filtroEstado;

      return coincideBusqueda && coincideCategoria && coincideEstado;
    })
  );

  let totalProductos = $derived(productos.length);

  let disponibles = $derived(
    productos.filter(p => Number(p.stock) > 0).length
  );

  let agotados = $derived(
    productos.filter(p => Number(p.stock) === 0).length
  );

  let valorInventario = $derived(
    productos.reduce(
      (total, p) => total + Number(p.precio) * Number(p.stock),
      0
    )
  );

  async function verificarAdministrador() {
    const { data: auth, error: authError } =
      await supabase.auth.getUser();

    if (authError || !auth.user) {
      goto('/login');
      return false;
    }

    const { data: perfil, error: perfilError } = await supabase
      .from('clientes')
      .select('rol')
      .eq('id', auth.user.id)
      .single();

    if (perfilError || perfil?.rol !== 'admin') {
      goto('/');
      return false;
    }

    return true;
  }

  async function cargarProductos() {
    cargando = true;
    error = '';
    mensaje = '';

    try {
      const autorizado = await verificarAdministrador();

      if (!autorizado) return;

      const { data, error: consultaError } = await supabase
        .from('productos')
        .select('*')
        .order('created_at', { ascending: false });

      if (consultaError) throw consultaError;

      productos = data || [];
    } catch (e) {
      error = e.message || 'No se pudieron cargar los productos.';
    } finally {
      cargando = false;
    }
  }

  function abrirNuevo() {
    productoEditando = null;

    formulario = {
      nombre: '',
      descripcion: '',
      categoria: 'Celulares',
      precio: '',
      stock: 0,
      imagen_url: ''
    };

    error = '';
    mensaje = '';
    modalAbierto = true;
  }

  function abrirEdicion(producto) {
    productoEditando = producto;

    formulario = {
      nombre: producto.nombre,
      descripcion: producto.descripcion || '',
      categoria: producto.categoria || 'Otros',
      precio: producto.precio,
      stock: producto.stock,
      imagen_url: producto.imagen_url || ''
    };

    error = '';
    mensaje = '';
    modalAbierto = true;
  }

  function cerrarModal() {
    modalAbierto = false;
    productoEditando = null;
  }

  async function guardarProducto() {
    error = '';
    mensaje = '';

    if (!formulario.nombre.trim()) {
      error = 'Debes escribir el nombre del producto.';
      return;
    }

    if (
      formulario.precio === '' ||
      !Number.isFinite(Number(formulario.precio)) ||
      Number(formulario.precio) < 0
    ) {
      error = 'Introduce un precio válido.';
      return;
    }

    if (
      !Number.isInteger(Number(formulario.stock)) ||
      Number(formulario.stock) < 0
    ) {
      error = 'La cantidad debe ser un número entero igual o mayor que cero.';
      return;
    }

    const datos = {
      nombre: formulario.nombre.trim(),
      descripcion: formulario.descripcion.trim(),
      categoria: formulario.categoria,
      precio: Number(formulario.precio),
      stock: Number(formulario.stock),
      imagen_url: formulario.imagen_url.trim() || null
    };

    guardando = true;

    try {
      let resultado;

      if (productoEditando) {
        resultado = await supabase
          .from('productos')
          .update(datos)
          .eq('id', productoEditando.id);
      } else {
        resultado = await supabase
          .from('productos')
          .insert([datos]);
      }

      if (resultado.error) throw resultado.error;

      cerrarModal();
      mensaje = productoEditando
        ? 'Producto actualizado correctamente.'
        : 'Producto registrado correctamente.';

      await cargarProductos();
    } catch (e) {
      error = e.message || 'No se pudo guardar el producto.';
    } finally {
      guardando = false;
    }
  }

  async function eliminarProducto(producto) {
    const confirmar = window.confirm(
      `¿Seguro que deseas eliminar "${producto.nombre}"? Esta acción no se puede deshacer.`
    );

    if (!confirmar) return;

    error = '';
    mensaje = '';

    const { error: eliminarError } = await supabase
      .from('productos')
      .delete()
      .eq('id', producto.id);

    if (eliminarError) {
      error = eliminarError.message;
      return;
    }

    mensaje = 'Producto eliminado correctamente.';
    await cargarProductos();
  }

  function formatoPrecio(precio) {
    return new Intl.NumberFormat('es-DO', {
      style: 'currency',
      currency: 'DOP',
      minimumFractionDigits: 2
    }).format(Number(precio));
  }

  function formatoFecha(fecha) {
    if (!fecha) return 'Sin fecha';

    return new Date(fecha).toLocaleDateString('es-DO', {
      day: '2-digit',
      month: 'short',
      year: 'numeric'
    });
  }

  onMount(cargarProductos);
</script>

<svelte:head>
  <title>Productos | JonathanGSM</title>
</svelte:head>

<div class="pagina">
  <div class="encabezado">
    <div>
      <span class="etiqueta">INVENTARIO DEL NEGOCIO</span>
      <h1>Productos</h1>
      <p>Administra el catálogo y controla las existencias de JonathanGSM.</p>
    </div>

    <button class="btn-principal" onclick={abrirNuevo}>
      + Nuevo producto
    </button>
  </div>

  {#if mensaje}
    <div class="mensaje-exito">{mensaje}</div>
  {/if}

  {#if error && !modalAbierto}
    <div class="mensaje-error">{error}</div>
  {/if}

  <div class="estadisticas">
    <div class="tarjeta">
      <span>Total de productos</span>
      <strong>{totalProductos}</strong>
      <small>Productos registrados</small>
    </div>

    <div class="tarjeta">
      <span>Disponibles</span>
      <strong class="numero-verde">{disponibles}</strong>
      <small>Con existencias</small>
    </div>

    <div class="tarjeta">
      <span>Agotados</span>
      <strong class="numero-rojo">{agotados}</strong>
      <small>Sin existencias</small>
    </div>

    <div class="tarjeta">
      <span>Valor del inventario</span>
      <strong class="valor">{formatoPrecio(valorInventario)}</strong>
      <small>Precio por cantidad disponible</small>
    </div>
  </div>

  <section class="contenido">
    <div class="barra">
      <div>
        <h2>Catálogo de productos</h2>
        <p>Consulta, registra y actualiza tus productos.</p>
      </div>

      <button class="btn-secundario" onclick={cargarProductos}>
        ↻ Actualizar
      </button>
    </div>

    <div class="filtros">
      <input
        type="search"
        placeholder="Buscar producto..."
        bind:value={busqueda}
      />

      <select bind:value={filtroCategoria}>
        <option value="Todas">Todas las categorías</option>
        {#each categorias as categoria}
          <option value={categoria}>{categoria}</option>
        {/each}
      </select>

      <select bind:value={filtroEstado}>
        <option value="Todos">Todos los estados</option>
        <option value="Disponible">Disponible</option>
        <option value="Agotado">Agotado</option>
      </select>
    </div>

    {#if cargando}
      <div class="vacio">Cargando productos...</div>
    {:else if productosFiltrados.length === 0}
      <div class="vacio">
        <div class="icono-vacio">▣</div>
        <h3>No hay productos para mostrar</h3>
        <p>Registra un producto nuevo o modifica los filtros de búsqueda.</p>
        <button class="btn-principal" onclick={abrirNuevo}>
          Registrar primer producto
        </button>
      </div>
    {:else}
      <div class="tabla-contenedor">
        <table>
          <thead>
            <tr>
              <th>PRODUCTO</th>
              <th>CATEGORÍA</th>
              <th>PRECIO</th>
              <th>EXISTENCIAS</th>
              <th>ESTADO</th>
              <th>REGISTRO</th>
              <th>ACCIONES</th>
            </tr>
          </thead>

          <tbody>
            {#each productosFiltrados as producto (producto.id)}
              <tr>
                <td>
                  <div class="producto-info">
                    {#if producto.imagen_url}
                      <img
                        src={producto.imagen_url}
                        alt={producto.nombre}
                        class="imagen-producto"
                      />
                    {:else}
                      <div class="imagen-vacia">▣</div>
                    {/if}

                    <div>
                      <strong>{producto.nombre}</strong>
                      <small>{producto.descripcion || 'Sin descripción'}</small>
                    </div>
                  </div>
                </td>

                <td>{producto.categoria}</td>

                <td class="precio">{formatoPrecio(producto.precio)}</td>

                <td>{producto.stock}</td>

                <td>
                  {#if Number(producto.stock) > 0}
                    <span class="estado disponible">Disponible</span>
                  {:else}
                    <span class="estado agotado">Agotado</span>
                  {/if}
                </td>

                <td>{formatoFecha(producto.created_at)}</td>

                <td>
                  <div class="acciones">
                    <button
                      class="editar"
                      title="Editar producto"
                      onclick={() => abrirEdicion(producto)}
                    >
                      Editar
                    </button>

                    <button
                      class="eliminar"
                      title="Eliminar producto"
                      onclick={() => eliminarProducto(producto)}
                    >
                      Eliminar
                    </button>
                  </div>
                </td>
              </tr>
            {/each}
          </tbody>
        </table>
      </div>

      <div class="pie-tabla">
        Mostrando {productosFiltrados.length} de {productos.length} productos.
      </div>
    {/if}
  </section>
</div>

{#if modalAbierto}
  <div class="fondo-modal" role="presentation" onclick={(e) => {
    if (e.target === e.currentTarget) cerrarModal();
  }}>
    <section class="modal" role="dialog" aria-modal="true" aria-labelledby="titulo-modal">
      <div class="modal-encabezado">
        <div>
          <span class="etiqueta">CATÁLOGO</span>
          <h2 id="titulo-modal">
            {productoEditando ? 'Editar producto' : 'Nuevo producto'}
          </h2>
          <p>Completa los datos del producto.</p>
        </div>

        <button class="cerrar" onclick={cerrarModal}>×</button>
      </div>

      {#if error}
        <div class="mensaje-error">{error}</div>
      {/if}

      <form onsubmit={(e) => {
        e.preventDefault();
        guardarProducto();
      }}>
        <label>
          Nombre del producto *
          <input
            type="text"
            bind:value={formulario.nombre}
            placeholder="Ej. Samsung Galaxy A15"
            required
          />
        </label>

        <label>
          Descripción
          <textarea
            bind:value={formulario.descripcion}
            placeholder="Describe brevemente el producto..."
            rows="3"
          ></textarea>
        </label>

        <div class="fila">
          <label>
            Categoría *
            <select bind:value={formulario.categoria}>
              {#each categorias as categoria}
                <option value={categoria}>{categoria}</option>
              {/each}
            </select>
          </label>

          <label>
            Precio (RD$) *
            <input
              type="number"
              min="0"
              step="0.01"
              bind:value={formulario.precio}
              placeholder="0.00"
              required
            />
          </label>
        </div>

        <div class="fila">
          <label>
            Cantidad disponible *
            <input
              type="number"
              min="0"
              step="1"
              bind:value={formulario.stock}
              required
            />
          </label>

          <label>
            Enlace de imagen (opcional)
            <input
              type="url"
              bind:value={formulario.imagen_url}
              placeholder="https://..."
            />
          </label>
        </div>

        <div class="modal-acciones">
          <button
            type="button"
            class="btn-secundario"
            onclick={cerrarModal}
            disabled={guardando}
          >
            Cancelar
          </button>

          <button
            type="submit"
            class="btn-principal"
            disabled={guardando}
          >
            {guardando
              ? 'Guardando...'
              : productoEditando
                ? 'Guardar cambios'
                : 'Registrar producto'}
          </button>
        </div>
      </form>
    </section>
  </div>
{/if}

<style>
  .pagina {
    color: #e8edf7;
  }

  .encabezado {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 20px;
    margin-bottom: 28px;
  }

  .etiqueta {
    color: #5598ff;
    font-size: 11px;
    font-weight: 700;
    letter-spacing: 1.5px;
  }

  h1 {
    color: #fff;
    font-size: 30px;
    margin: 8px 0;
  }

  .encabezado p,
  .barra p,
  .modal-encabezado p {
    color: #8490a5;
    font-size: 14px;
    margin: 0;
  }

  button, input, select, textarea {
    font: inherit;
  }

  button {
    cursor: pointer;
  }

  button:disabled {
    opacity: .6;
    cursor: not-allowed;
  }

  .btn-principal {
    background: #2878ed;
    color: white;
    border: 1px solid #3988fa;
    border-radius: 9px;
    padding: 11px 17px;
    font-weight: 600;
  }

  .btn-principal:hover {
    background: #1765d3;
  }

  .btn-secundario {
    background: #172b49;
    border: 1px solid #29466e;
    color: #dceaff;
    border-radius: 9px;
    padding: 10px 15px;
  }

  .estadisticas {
    display: grid;
    grid-template-columns: repeat(4, minmax(0, 1fr));
    gap: 16px;
    margin-bottom: 25px;
  }

  .tarjeta {
    background: #111c2e;
    border: 1px solid #24334b;
    border-radius: 12px;
    padding: 20px;
    min-width: 0;
  }

  .tarjeta span,
  .tarjeta small {
    display: block;
    color: #8d9bb0;
    font-size: 13px;
  }

  .tarjeta strong {
    display: block;
    color: #fff;
    font-size: 27px;
    margin: 12px 0 5px;
    overflow-wrap: anywhere;
  }

  .tarjeta .valor {
    font-size: 20px;
  }

  .numero-verde {
    color: #6cdda0 !important;
  }

  .numero-rojo {
    color: #ff929c !important;
  }

  .contenido {
    background: #111c2e;
    border: 1px solid #24334b;
    border-radius: 13px;
    overflow: hidden;
  }

  .barra {
    padding: 22px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 18px;
    border-bottom: 1px solid #24334b;
  }

  h2 {
    color: #fff;
    font-size: 17px;
    margin: 0 0 7px;
  }

  .filtros {
    display: flex;
    gap: 12px;
    padding: 18px 22px;
  }

  input, select, textarea {
    background: #0b1525;
    color: #e8edf7;
    border: 1px solid #30415a;
    border-radius: 8px;
    padding: 11px;
    outline: none;
    width: 100%;
    min-width: 0;
  }

  input:focus, select:focus, textarea:focus {
    border-color: #438cff;
  }

  .filtros input {
    flex: 1;
  }

  .filtros select {
    width: auto;
    min-width: 180px;
  }

  .tabla-contenedor {
    overflow-x: auto;
  }

  table {
    width: 100%;
    border-collapse: collapse;
    min-width: 1000px;
  }

  th {
    text-align: left;
    color: #8291a8;
    font-size: 10px;
    letter-spacing: 1px;
    padding: 15px;
    background: #0e1929;
  }

  td {
    padding: 15px;
    border-top: 1px solid #24334b;
    font-size: 13px;
    color: #d5deeb;
    vertical-align: middle;
  }

  .producto-info {
    display: flex;
    align-items: center;
    gap: 11px;
    min-width: 190px;
  }

  .producto-info strong,
  .producto-info small {
    display: block;
  }

  .producto-info strong {
    color: #fff;
    margin-bottom: 5px;
  }

  .producto-info small {
    color: #8291a8;
    max-width: 180px;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  .imagen-producto, .imagen-vacia {
    width: 43px;
    height: 43px;
    border-radius: 8px;
    object-fit: cover;
    flex-shrink: 0;
  }

  .imagen-vacia {
    display: grid;
    place-items: center;
    background: #1c2d46;
    color: #80a9e4;
    font-size: 20px;
  }

  .precio {
    color: #8bbcff;
    font-weight: 600;
  }

  .estado {
    display: inline-block;
    padding: 6px 9px;
    border-radius: 20px;
    font-size: 11px;
    white-space: nowrap;
  }

  .disponible {
    background: #174634;
    color: #81e0ac;
  }

  .agotado {
    background: #4b252c;
    color: #ff9da7;
  }

  .acciones {
    display: flex;
    gap: 7px;
  }

  .acciones button {
    padding: 7px 9px;
    border-radius: 6px;
    font-size: 11px;
  }

  .editar {
    background: #173b61;
    border: 1px solid #285787;
    color: #9bceff;
  }

  .eliminar {
    background: #48252d;
    border: 1px solid #68323d;
    color: #ffadb5;
  }

  .pie-tabla {
    padding: 15px 20px;
    border-top: 1px solid #24334b;
    color: #8490a5;
    font-size: 12px;
  }

  .vacio {
    padding: 55px 20px;
    text-align: center;
    color: #8490a5;
  }

  .icono-vacio {
    font-size: 32px;
    color: #6d9fe9;
  }

  .vacio h3 {
    color: #e8edf7;
    margin-bottom: 7px;
  }

  .vacio p {
    margin-bottom: 20px;
    font-size: 13px;
  }

  .mensaje-exito, .mensaje-error {
    padding: 13px 16px;
    margin-bottom: 17px;
    border-radius: 8px;
    font-size: 13px;
  }

  .mensaje-exito {
    background: #174634;
    color: #9be6b9;
  }

  .mensaje-error {
    background: #48252d;
    color: #ffb0b8;
  }

  .fondo-modal {
    position: fixed;
    inset: 0;
    z-index: 100;
    background: rgba(2, 8, 18, .78);
    display: grid;
    place-items: center;
    padding: 20px;
    overflow-y: auto;
  }

  .modal {
    width: min(620px, 100%);
    background: #111c2e;
    border: 1px solid #30415a;
    border-radius: 15px;
    padding: 25px;
    max-height: 90vh;
    overflow-y: auto;
    box-shadow: 0 20px 70px rgba(0,0,0,.4);
  }

  .modal-encabezado {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    margin-bottom: 23px;
  }

  .modal-encabezado h2 {
    font-size: 22px;
    margin: 8px 0;
  }

  .cerrar {
    background: transparent;
    border: none;
    color: #9aa9bf;
    font-size: 27px;
  }

  form {
    display: flex;
    flex-direction: column;
    gap: 17px;
  }

  form label {
    display: flex;
    flex-direction: column;
    gap: 8px;
    color: #cbd5e4;
    font-size: 13px;
  }

  textarea {
    resize: vertical;
  }

  .fila {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 14px;
  }

  .modal-acciones {
    display: flex;
    justify-content: flex-end;
    gap: 10px;
    margin-top: 10px;
  }

  @media (max-width: 900px) {
    .estadisticas {
      grid-template-columns: repeat(2, minmax(0, 1fr));
    }

    .filtros {
      flex-direction: column;
    }

    .filtros select {
      width: 100%;
    }
  }

  @media (max-width: 550px) {
    .encabezado {
      align-items: flex-start;
      flex-direction: column;
    }

    .estadisticas {
      gap: 10px;
    }

    .tarjeta {
      padding: 14px;
    }

    .tarjeta strong {
      font-size: 22px;
    }

    .barra {
      align-items: flex-start;
      flex-direction: column;
    }

    .fila {
      grid-template-columns: 1fr;
    }

    .modal {
      padding: 18px;
    }

    .modal-acciones {
      flex-direction: column-reverse;
    }

    .modal-acciones button {
      width: 100%;
    }
  }
</style>
