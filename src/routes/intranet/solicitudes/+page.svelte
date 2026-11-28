
<script>
  import { onMount } from 'svelte';
  import { goto } from '$app/navigation';
  import { supabase } from '#lib/supabase.js';

  let solicitudes = $state([]);
  let clientes = $state([]);
  let busqueda = $state('');
  let filtroEstado = $state('Todos');
  let cargando = $state(true);
  let error = $state('');
  let actualizando = $state(null);
  let solicitudSeleccionada = $state(null);

  const estados = ['Pendiente', 'En proceso', 'Completada', 'Cancelada'];

  async function verificarEmpleado() {
    const { data: { user }, error: authError } =
      await supabase.auth.getUser();

    if (authError || !user) {
      await goto('/intranet', { replaceState: true });
      return null;
    }

    const { data: perfil, error: perfilError } = await supabase
      .from('clientes')
      .select('id, nombre, rol')
      .eq('id', user.id)
      .single();

    if (perfilError || !perfil) {
      await goto('/intranet', { replaceState: true });
      return null;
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

      return null;
    }

    return perfil;
  }

  async function cargarSolicitudes() {
    cargando = true;
    error = '';

    try {
      const perfil = await verificarEmpleado();

      if (!perfil) return;

      const { data: datosClientes, error: errorClientes } =
        await supabase
          .from('clientes')
          .select('id, nombre, email, telefono');

      if (errorClientes) throw errorClientes;

      const { data: datosSolicitudes, error: errorSolicitudes } =
        await supabase
          .from('solicitudes')
          .select('*')
          .order('created_at', { ascending: false });

      if (errorSolicitudes) throw errorSolicitudes;

      clientes = datosClientes || [];
      solicitudes = datosSolicitudes || [];

    } catch (e) {
      error = e.message || 'No se pudieron cargar las solicitudes.';
    } finally {
      cargando = false;
    }
  }

  function obtenerCliente(id) {
    return clientes.find(cliente => cliente.id === id);
  }

  let solicitudesFiltradas = $derived(
    solicitudes.filter(solicitud => {
      const cliente = obtenerCliente(solicitud.cliente_id);
      const texto = busqueda.toLowerCase();

      const coincideBusqueda =
        (cliente?.nombre || '').toLowerCase().includes(texto) ||
        (cliente?.email || '').toLowerCase().includes(texto) ||
        (solicitud.servicio || '').toLowerCase().includes(texto) ||
        (solicitud.descripcion || '').toLowerCase().includes(texto);

      const coincideEstado =
        filtroEstado === 'Todos' ||
        solicitud.estado === filtroEstado;

      return coincideBusqueda && coincideEstado;
    })
  );

  async function cambiarEstado(id, nuevoEstado) {
    actualizando = id;
    error = '';

    try {
      const { error: updateError } = await supabase
        .from('solicitudes')
        .update({ estado: nuevoEstado })
        .eq('id', id);

      if (updateError) throw updateError;

      solicitudes = solicitudes.map(solicitud =>
        solicitud.id === id
          ? { ...solicitud, estado: nuevoEstado }
          : solicitud
      );

      if (solicitudSeleccionada?.id === id) {
        solicitudSeleccionada = {
          ...solicitudSeleccionada,
          estado: nuevoEstado
        };
      }

    } catch (e) {
      error = e.message || 'No se pudo actualizar el estado.';
    } finally {
      actualizando = null;
    }
  }

  function formatoFecha(fecha) {
    if (!fecha) return 'Sin fecha';

    return new Date(fecha).toLocaleString('es-DO', {
      day: '2-digit',
      month: 'long',
      year: 'numeric',
      hour: '2-digit',
      minute: '2-digit'
    });
  }

  function contarEstado(estado) {
    return solicitudes.filter(s => s.estado === estado).length;
  }

  onMount(() => {
    cargarSolicitudes();
  });
</script>

<svelte:head>
  <title>Solicitudes de clientes | Intranet JonathanGSM</title>
  <meta
    name="description"
    content="Gestión de solicitudes de servicios de JonathanGSM."
  />
</svelte:head>

<div class="pagina">

  <div class="encabezado">
    <div>
      <span class="etiqueta">GESTIÓN DE SERVICIOS</span>
      <h1>Solicitudes de clientes</h1>
      <p>
        Consulta las solicitudes recibidas y da seguimiento
        a los servicios solicitados.
      </p>
    </div>

    <button class="boton-actualizar" onclick={cargarSolicitudes}>
      ↻ Actualizar
    </button>
  </div>

  <section class="estadisticas">
    <article class="tarjeta">
      <span>Total de solicitudes</span>
      <strong>{solicitudes.length}</strong>
    </article>

    <article class="tarjeta">
      <span>Pendientes</span>
      <strong>{contarEstado('Pendiente')}</strong>
    </article>

    <article class="tarjeta">
      <span>En proceso</span>
      <strong>{contarEstado('En proceso')}</strong>
    </article>

    <article class="tarjeta">
      <span>Completadas</span>
      <strong>{contarEstado('Completada')}</strong>
    </article>
  </section>

  <section class="contenido">
    <div class="barra">
      <div>
        <h2>Listado de solicitudes</h2>
        <p>Selecciona una solicitud para consultar sus detalles.</p>
      </div>

      <div class="filtros">
        <input
          type="search"
          placeholder="Buscar cliente o servicio..."
          bind:value={busqueda}
        />

        <select bind:value={filtroEstado}>
          <option value="Todos">Todos los estados</option>
          {#each estados as estado}
            <option value={estado}>{estado}</option>
          {/each}
        </select>
      </div>
    </div>

    {#if error}
      <div class="error">
        <strong>No se pudo completar la operación.</strong>
        <p>{error}</p>
      </div>
    {/if}

    {#if cargando}
      <div class="vacio">
        <div class="loader"></div>
        <p>Cargando solicitudes...</p>
      </div>

    {:else if solicitudesFiltradas.length === 0}
      <div class="vacio">
        <span class="vacio-icono">▤</span>
        <h3>No hay solicitudes</h3>
        <p>No se encontraron solicitudes con esos criterios.</p>
      </div>

    {:else}
      <div class="tabla-contenedor">
        <table>
          <thead>
            <tr>
              <th>CLIENTE</th>
              <th>SERVICIO</th>
              <th>FECHA</th>
              <th>ESTADO</th>
              <th>DETALLES</th>
              <th>ACTUALIZAR</th>
            </tr>
          </thead>

          <tbody>
            {#each solicitudesFiltradas as solicitud (solicitud.id)}
              {@const cliente = obtenerCliente(solicitud.cliente_id)}

              <tr>
                <td>
                  <strong>
                    {cliente?.nombre || 'Cliente no encontrado'}
                  </strong>
                  <small>{cliente?.email || 'Sin correo'}</small>
                  <small>{cliente?.telefono || 'Sin teléfono'}</small>
                </td>

                <td>{solicitud.servicio || 'Sin servicio'}</td>

                <td>{formatoFecha(solicitud.created_at)}</td>

                <td>
                  <span
                    class="estado"
                    class:pendiente={solicitud.estado === 'Pendiente'}
                    class:proceso={solicitud.estado === 'En proceso'}
                    class:completada={solicitud.estado === 'Completada'}
                    class:cancelada={solicitud.estado === 'Cancelada'}
                  >
                    {solicitud.estado || 'Sin estado'}
                  </span>
                </td>

                <td>
                  <button
                    class="boton-detalles"
                    onclick={() => solicitudSeleccionada = solicitud}
                  >
                    Ver detalles
                  </button>
                </td>

                <td>
                  <select
                    value={solicitud.estado}
                    disabled={actualizando === solicitud.id}
                    onchange={e => cambiarEstado(
                      solicitud.id,
                      e.currentTarget.value
                    )}
                  >
                    {#each estados as estado}
                      <option value={estado}>{estado}</option>
                    {/each}
                  </select>
                </td>
              </tr>
            {/each}
          </tbody>
        </table>
      </div>
    {/if}
  </section>

  <div class="pie">
    <span>JonathanGSM · Intranet</span>
    <span>Gestión interna de servicios</span>
  </div>
</div>

{#if solicitudSeleccionada}
  <div
    class="modal-fondo"
    role="presentation"
    onclick={e => {
      if (e.target === e.currentTarget) solicitudSeleccionada = null;
    }}
    onkeydown={e => {
      if (e.key === 'Escape') solicitudSeleccionada = null;
    }}
  >
    <section
      class="modal"
      role="dialog"
      aria-modal="true"
      aria-labelledby="titulo-modal"
    >
      <div class="modal-encabezado">
        <div>
          <span class="etiqueta">INFORMACIÓN DEL SERVICIO</span>
          <h2 id="titulo-modal">Detalle de solicitud</h2>
        </div>

        <button
          class="cerrar-modal"
          onclick={() => solicitudSeleccionada = null}
          aria-label="Cerrar detalles"
        >
          ×
        </button>
      </div>

      <div class="detalle">
        <span>CLIENTE</span>
        <strong>
          {obtenerCliente(solicitudSeleccionada.cliente_id)?.nombre
            || 'Cliente no encontrado'}
        </strong>
      </div>

      <div class="detalle">
        <span>CORREO ELECTRÓNICO</span>
        <strong>
          {obtenerCliente(solicitudSeleccionada.cliente_id)?.email
            || 'Sin correo'}
        </strong>
      </div>

      <div class="detalle">
        <span>TELÉFONO</span>
        <strong>
          {obtenerCliente(solicitudSeleccionada.cliente_id)?.telefono
            || 'Sin teléfono'}
        </strong>
      </div>

      <div class="detalle">
        <span>SERVICIO SOLICITADO</span>
        <strong>{solicitudSeleccionada.servicio || 'Sin servicio'}</strong>
      </div>

      <div class="detalle">
        <span>DESCRIPCIÓN</span>
        <p>
          {solicitudSeleccionada.descripcion || 'Sin descripción.'}
        </p>
      </div>

      <div class="detalle">
        <span>FECHA DE SOLICITUD</span>
        <strong>{formatoFecha(solicitudSeleccionada.created_at)}</strong>
      </div>

      <div class="detalle">
        <span>ESTADO ACTUAL</span>
        <strong>{solicitudSeleccionada.estado || 'Sin estado'}</strong>
      </div>

      <button
        class="boton-cerrar"
        onclick={() => solicitudSeleccionada = null}
      >
        Cerrar detalles
      </button>
    </section>
  </div>
{/if}

<style>
  .pagina {
    color: #e8edf7;
  }

  .encabezado {
    display: flex;
    align-items: center;
    justify-content: space-between;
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
    margin: 8px 0;
    color: #fff;
    font-size: 30px;
  }

  .encabezado p,
  .barra p {
    margin: 0;
    color: #8490a5;
    font-size: 14px;
  }

  button, input, select {
    font: inherit;
  }

  .boton-actualizar {
    padding: 11px 16px;
    border: 1px solid #29466e;
    border-radius: 9px;
    background: #172b49;
    color: #dceaff;
    cursor: pointer;
  }

  .estadisticas {
    display: grid;
    grid-template-columns: repeat(4, minmax(0, 1fr));
    gap: 16px;
    margin-bottom: 25px;
  }

  .tarjeta {
    padding: 20px;
    border: 1px solid #24334b;
    border-radius: 12px;
    background: #111c2e;
  }

  .tarjeta span {
    display: block;
    color: #8d9bb0;
    font-size: 13px;
  }

  .tarjeta strong {
    display: block;
    margin-top: 12px;
    color: white;
    font-size: 27px;
  }

  .contenido {
    overflow: hidden;
    border: 1px solid #24334b;
    border-radius: 13px;
    background: #111c2e;
  }

  .barra {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 18px;
    padding: 22px;
    border-bottom: 1px solid #24334b;
  }

  h2 {
    margin: 0 0 7px;
    color: #fff;
    font-size: 17px;
  }

  .filtros {
    display: flex;
    gap: 10px;
  }

  input, select {
    max-width: 100%;
    padding: 11px;
    outline: none;
    border: 1px solid #30415a;
    border-radius: 8px;
    background: #0b1525;
    color: #e8edf7;
  }

  input:focus, select:focus {
    border-color: #438cff;
  }

  input {
    min-width: 210px;
  }

  .tabla-contenedor {
    overflow-x: auto;
  }

  table {
    width: 100%;
    min-width: 950px;
    border-collapse: collapse;
  }

  th {
    padding: 15px;
    background: #0e1929;
    color: #8291a8;
    font-size: 10px;
    letter-spacing: 1px;
    text-align: left;
  }

  td {
    padding: 16px 15px;
    border-top: 1px solid #24334b;
    color: #d5deeb;
    font-size: 13px;
    vertical-align: middle;
  }

  td strong, td small {
    display: block;
  }

  td strong {
    margin-bottom: 5px;
    color: white;
  }

  td small {
    margin-top: 3px;
    color: #8291a8;
  }

  td select {
    min-width: 125px;
    padding: 8px;
    font-size: 12px;
  }

  .estado {
    display: inline-block;
    padding: 6px 9px;
    border-radius: 20px;
    font-size: 11px;
    white-space: nowrap;
  }

  .pendiente {
    background: #493718;
    color: #ffd17b;
  }

  .proceso {
    background: #173b61;
    color: #85c5ff;
  }

  .completada {
    background: #174634;
    color: #81e0ac;
  }

  .cancelada {
    background: #4b252c;
    color: #ff9da7;
  }

  .boton-detalles {
    padding: 8px 10px;
    border: 1px solid #34547b;
    border-radius: 7px;
    background: #172b49;
    color: #c6dcff;
    cursor: pointer;
    font-size: 12px;
  }

  .boton-detalles:hover {
    background: #23436d;
  }

  .vacio {
    padding: 55px 20px;
    color: #8490a5;
    text-align: center;
  }

  .vacio-icono {
    font-size: 30px;
  }

  .vacio h3 {
    color: #e8edf7;
    margin-bottom: 7px;
  }

  .loader {
    width: 30px;
    height: 30px;
    margin: 0 auto;
    border: 3px solid #34445d;
    border-top-color: #5598ff;
    border-radius: 50%;
    animation: girar .8s linear infinite;
  }

  .error {
    margin: 18px;
    padding: 14px;
    border-radius: 8px;
    background: #48252d;
    color: #ffb0b8;
    font-size: 13px;
  }

  .error p {
    margin-bottom: 0;
  }

  .pie {
    display: flex;
    justify-content: space-between;
    gap: 12px;
    margin-top: 28px;
    padding-top: 18px;
    border-top: 1px solid #24334b;
    color: #8291a8;
    font-size: 11px;
  }

  .modal-fondo {
    position: fixed;
    z-index: 1000;
    inset: 0;
    display: grid;
    place-items: center;
    padding: 20px;
    background: #020817bb;
    backdrop-filter: blur(5px);
  }

  .modal {
    width: min(540px, 100%);
    max-height: 90vh;
    overflow-y: auto;
    padding: 25px;
    border: 1px solid #30415a;
    border-radius: 15px;
    background: #111c2e;
    box-shadow: 0 20px 70px #0008;
  }

  .modal-encabezado {
    display: flex;
    align-items: flex-start;
    justify-content: space-between;
    gap: 15px;
    margin-bottom: 22px;
  }

  .modal-encabezado h2 {
    margin-top: 9px;
    font-size: 21px;
  }

  .cerrar-modal {
    width: 35px;
    height: 35px;
    border: 1px solid #34445d;
    border-radius: 8px;
    background: transparent;
    color: white;
    cursor: pointer;
    font-size: 23px;
  }

  .detalle {
    padding: 13px 0;
    border-bottom: 1px solid #26364e;
  }

  .detalle span {
    display: block;
    margin-bottom: 7px;
    color: #8291a8;
    font-size: 10px;
    font-weight: 700;
    letter-spacing: 1px;
  }

  .detalle strong,
  .detalle p {
    color: #e1e9f5;
    font-size: 13px;
    line-height: 1.6;
  }

  .detalle p {
    margin: 0;
    white-space: pre-wrap;
  }

  .boton-cerrar {
    width: 100%;
    margin-top: 22px;
    padding: 12px;
    border: 0;
    border-radius: 8px;
    background: #24518a;
    color: white;
    cursor: pointer;
    font-weight: 600;
  }

  @keyframes girar {
    to { transform: rotate(360deg); }
  }

  @media (max-width: 900px) {
    .estadisticas {
      grid-template-columns: repeat(2, minmax(0, 1fr));
    }

    .barra {
      align-items: stretch;
      flex-direction: column;
    }

    .filtros {
      flex-direction: column;
    }

    input {
      min-width: 0;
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
      padding: 15px;
    }

    .pie {
      flex-direction: column;
    }
  }
</style>
