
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

  const estados = ['Pendiente', 'En proceso', 'Completada', 'Cancelada'];

  async function cargarSolicitudes() {
    cargando = true;
    error = '';

    try {
      const { data: auth } = await supabase.auth.getUser();

      if (!auth.user) {
        goto('/login');
        return;
      }

      const { data: perfil, error: perfilError } = await supabase
        .from('clientes')
        .select('rol')
        .eq('id', auth.user.id)
        .single();

      if (perfilError || perfil?.rol !== 'admin') {
        goto('/');
        return;
      }

      const { data: datosClientes, error: clientesError } = await supabase
        .from('clientes')
        .select('id, nombre, email, telefono');

      if (clientesError) throw clientesError;

      const { data: datosSolicitudes, error: solicitudesError } = await supabase
        .from('solicitudes')
        .select('*')
        .order('created_at', { ascending: false });

      if (solicitudesError) throw solicitudesError;

      clientes = datosClientes || [];
      solicitudes = datosSolicitudes || [];
    } catch (e) {
      error = e.message || 'No se pudieron cargar las solicitudes.';
    } finally {
      cargando = false;
    }
  }

  function obtenerCliente(id) {
    return clientes.find((cliente) => cliente.id === id);
  }

  let solicitudesFiltradas = $derived(
    solicitudes.filter((solicitud) => {
      const cliente = obtenerCliente(solicitud.cliente_id);
      const texto = busqueda.toLowerCase();

      const coincideBusqueda =
        (cliente?.nombre || '').toLowerCase().includes(texto) ||
        (cliente?.email || '').toLowerCase().includes(texto) ||
        (solicitud.servicio || '').toLowerCase().includes(texto) ||
        (solicitud.descripcion || '').toLowerCase().includes(texto);

      const coincideEstado =
        filtroEstado === 'Todos' || solicitud.estado === filtroEstado;

      return coincideBusqueda && coincideEstado;
    })
  );

  async function cambiarEstado(id, nuevoEstado) {
    actualizando = id;
    error = '';

    const { error: updateError } = await supabase
      .from('solicitudes')
      .update({ estado: nuevoEstado })
      .eq('id', id);

    if (updateError) {
      error = updateError.message;
    } else {
      solicitudes = solicitudes.map((solicitud) =>
        solicitud.id === id
          ? { ...solicitud, estado: nuevoEstado }
          : solicitud
      );
    }

    actualizando = null;
  }

  function fechaFormato(fecha) {
    if (!fecha) return 'Sin fecha';

    return new Date(fecha).toLocaleDateString('es-DO', {
      day: '2-digit',
      month: 'short',
      year: 'numeric'
    });
  }

  onMount(cargarSolicitudes);
</script>

<svelte:head>
  <title>Solicitudes | Administración JonathanGSM</title>
</svelte:head>

<div class="pagina">
  <div class="encabezado">
    <div>
      <span class="etiqueta">GESTIÓN DEL NEGOCIO</span>
      <h1>Solicitudes</h1>
      <p>Administra y da seguimiento a los servicios solicitados por tus clientes.</p>
    </div>

    <button class="recargar" onclick={cargarSolicitudes}>
      ↻ Actualizar
    </button>
  </div>

  <div class="estadisticas">
    <div class="tarjeta">
      <span>Total de solicitudes</span>
      <strong>{solicitudes.length}</strong>
    </div>

    <div class="tarjeta">
      <span>Pendientes</span>
      <strong>{solicitudes.filter(s => s.estado === 'Pendiente').length}</strong>
    </div>

    <div class="tarjeta">
      <span>En proceso</span>
      <strong>{solicitudes.filter(s => s.estado === 'En proceso').length}</strong>
    </div>

    <div class="tarjeta">
      <span>Completadas</span>
      <strong>{solicitudes.filter(s => s.estado === 'Completada').length}</strong>
    </div>
  </div>

  <section class="contenido">
    <div class="barra">
      <div>
        <h2>Listado de solicitudes</h2>
        <p>Consulta los servicios y actualiza su progreso.</p>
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
      <div class="error">{error}</div>
    {/if}

    {#if cargando}
      <div class="vacio">Cargando solicitudes...</div>
    {:else if solicitudesFiltradas.length === 0}
      <div class="vacio">
        <span>▤</span>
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
              <th>DESCRIPCIÓN</th>
              <th>FECHA</th>
              <th>ESTADO</th>
              <th>ACTUALIZAR</th>
            </tr>
          </thead>

          <tbody>
            {#each solicitudesFiltradas as solicitud (solicitud.id)}
              {@const cliente = obtenerCliente(solicitud.cliente_id)}

              <tr>
                <td>
                  <strong>{cliente?.nombre || 'Cliente no encontrado'}</strong>
                  <small>{cliente?.email || 'Sin correo'}</small>
                  <small>{cliente?.telefono || 'Sin teléfono'}</small>
                </td>

                <td>{solicitud.servicio}</td>

                <td class="descripcion">
                  {solicitud.descripcion || 'Sin descripción'}
                </td>

                <td>{fechaFormato(solicitud.created_at)}</td>

                <td>
                  <span class="estado" class:pendiente={solicitud.estado === 'Pendiente'} class:proceso={solicitud.estado === 'En proceso'} class:completada={solicitud.estado === 'Completada'} class:cancelada={solicitud.estado === 'Cancelada'}>
                    {solicitud.estado || 'Sin estado'}
                  </span>
                </td>

                <td>
                  <select
                    value={solicitud.estado}
                    disabled={actualizando === solicitud.id}
                    onchange={(e) => cambiarEstado(solicitud.id, e.currentTarget.value)}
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
</div>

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
    font-size: 30px;
    margin: 8px 0;
    color: #fff;
  }

  .encabezado p,
  .barra p {
    color: #8490a5;
    font-size: 14px;
    margin: 0;
  }

  button, input, select {
    font: inherit;
  }

  .recargar {
    background: #172b49;
    border: 1px solid #29466e;
    color: #dceaff;
    border-radius: 9px;
    padding: 11px 16px;
    cursor: pointer;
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
  }

  .tarjeta span {
    display: block;
    color: #8d9bb0;
    font-size: 13px;
  }

  .tarjeta strong {
    display: block;
    color: #fff;
    font-size: 27px;
    margin-top: 12px;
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
    gap: 10px;
  }

  input, select {
    background: #0b1525;
    color: #e8edf7;
    border: 1px solid #30415a;
    border-radius: 8px;
    padding: 11px;
    outline: none;
    max-width: 100%;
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
    border-collapse: collapse;
    min-width: 850px;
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
    padding: 16px 15px;
    border-top: 1px solid #24334b;
    font-size: 13px;
    color: #d5deeb;
    vertical-align: middle;
  }

  td strong, td small {
    display: block;
  }

  td strong {
    color: #fff;
    margin-bottom: 5px;
  }

  td small {
    color: #8291a8;
    margin-top: 3px;
  }

  .descripcion {
    max-width: 220px;
    line-height: 1.5;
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

  td select {
    padding: 8px;
    font-size: 12px;
    min-width: 125px;
  }

  .vacio {
    padding: 55px 20px;
    text-align: center;
    color: #8490a5;
  }

  .vacio span {
    font-size: 30px;
  }

  .vacio h3 {
    color: #e8edf7;
    margin-bottom: 7px;
  }

  .error {
    margin: 18px;
    padding: 13px;
    border-radius: 8px;
    background: #48252d;
    color: #ffb0b8;
    font-size: 13px;
  }

  @media (max-width: 900px) {
    .estadisticas {
      grid-template-columns: repeat(2, 1fr);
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

  @media (max-width: 500px) {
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
  }
</style>
