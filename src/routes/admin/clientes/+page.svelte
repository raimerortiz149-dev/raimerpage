
<script>
    import { onMount } from 'svelte';
    import { goto } from '$app/navigation';
    import { supabase } from '#lib/supabase.js';

    let clientes = $state([]);
    let busqueda = $state('');
    let filtro = $state('Todos');
    let cargando = $state(true);
    let error = $state('');

    const clientesFiltrados = $derived(
        clientes.filter((cliente) => {
            const texto = busqueda.toLowerCase();

            const coincideBusqueda =
                (cliente.nombre || '').toLowerCase().includes(texto) ||
                (cliente.email || '').toLowerCase().includes(texto) ||
                (cliente.telefono || '').toLowerCase().includes(texto);

            const coincideRol =
                filtro === 'Todos' || cliente.rol === filtro;

            return coincideBusqueda && coincideRol;
        })
    );

    async function cargarClientes() {
        cargando = true;
        error = '';

        try {
            const { data: { user }, error: authError } =
                await supabase.auth.getUser();

            if (authError || !user) {
                await goto('/login');
                return;
            }

            const { data: perfil, error: perfilError } = await supabase
                .from('clientes')
                .select('rol')
                .eq('id', user.id)
                .single();

            if (perfilError || perfil?.rol !== 'admin') {
                await goto('/');
                return;
            }

            const { data, error: consultaError } = await supabase
                .from('clientes')
                .select('*')
                .order('created_at', { ascending: false });

            if (consultaError) throw consultaError;

            clientes = data || [];

        } catch (err) {
            console.error('Error cargando clientes:', err);
            error = err.message || 'No se pudieron cargar los clientes.';
        } finally {
            cargando = false;
        }
    }

    function fechaFormato(fecha) {
        if (!fecha) return 'Sin fecha';

        return new Date(fecha).toLocaleDateString('es-DO', {
            day: '2-digit',
            month: 'short',
            year: 'numeric'
        });
    }

    onMount(cargarClientes);
</script>

<svelte:head>
    <title>Clientes | JonathanGSM</title>
</svelte:head>

<div class="page">

    <div class="heading">
        <div>
            <span class="eyebrow">GESTIÓN DE CLIENTES</span>
            <h2>Clientes</h2>
            <p>Consulta y administra los clientes registrados en JonathanGSM.</p>
        </div>

        <button class="refresh" onclick={cargarClientes}>
            ↻ Actualizar
        </button>
    </div>

    <div class="stats">
        <div class="stat-card">
            <span class="stat-icon">♙</span>
            <div>
                <span class="stat-label">Total registrados</span>
                <strong>{clientes.length}</strong>
            </div>
        </div>

        <div class="stat-card">
            <span class="stat-icon blue">✓</span>
            <div>
                <span class="stat-label">Clientes</span>
                <strong>{clientes.filter(c => c.rol !== 'admin').length}</strong>
            </div>
        </div>

        <div class="stat-card">
            <span class="stat-icon purple">⚙</span>
            <div>
                <span class="stat-label">Administradores</span>
                <strong>{clientes.filter(c => c.rol === 'admin').length}</strong>
            </div>
        </div>
    </div>

    <section class="panel">
        <div class="panel-heading">
            <div>
                <h3>Directorio de clientes</h3>
                <span>Información de las cuentas registradas</span>
            </div>
            <span class="counter">{clientesFiltrados.length} resultados</span>
        </div>

        <div class="filters">
            <div class="search">
                <span>⌕</span>
                <input
                    type="search"
                    placeholder="Buscar por nombre, correo o teléfono..."
                    bind:value={busqueda}
                />
            </div>

            <select bind:value={filtro}>
                <option value="Todos">Todos los roles</option>
                <option value="cliente">Clientes</option>
                <option value="admin">Administradores</option>
            </select>
        </div>

        {#if cargando}
            <div class="empty">
                <div class="loader"></div>
                <p>Cargando clientes...</p>
            </div>

        {:else if error}
            <div class="empty error">
                <strong>No se pudieron cargar los datos</strong>
                <p>{error}</p>
                <button class="refresh" onclick={cargarClientes}>
                    Intentar nuevamente
                </button>
            </div>

        {:else if clientesFiltrados.length === 0}
            <div class="empty">
                <span class="empty-icon">♙</span>
                <strong>No hay clientes para mostrar</strong>
                <p>Prueba con otro término de búsqueda o filtro.</p>
            </div>

        {:else}
            <div class="table-wrap">
                <table>
                    <thead>
                        <tr>
                            <th>CLIENTE</th>
                            <th>CONTACTO</th>
                            <th>ROL</th>
                            <th>REGISTRO</th>
                        </tr>
                    </thead>

                    <tbody>
                        {#each clientesFiltrados as cliente (cliente.id)}
                            <tr>
                                <td>
                                    <div class="identity">
                                        <div class="avatar">
                                            {(cliente.nombre || 'C').charAt(0).toUpperCase()}
                                        </div>
                                        <div>
                                            <strong>{cliente.nombre || 'Sin nombre'}</strong>
                                            <small>ID: {cliente.id?.slice(0, 8) || '—'}</small>
                                        </div>
                                    </div>
                                </td>

                                <td>
                                    <div class="contact">
                                        <span>{cliente.email || 'Sin correo'}</span>
                                        <small>{cliente.telefono || 'Sin teléfono'}</small>
                                    </div>
                                </td>

                                <td>
                                    <span class:admin={cliente.rol === 'admin'} class="role">
                                        {cliente.rol || 'Sin rol'}
                                    </span>
                                </td>

                                <td class="date">
                                    {fechaFormato(cliente.created_at)}
                                </td>
                            </tr>
                        {/each}
                    </tbody>
                </table>
            </div>
        {/if}
    </section>

    <div class="note">
        <span>ℹ</span>
        Los datos mostrados provienen de la tabla <strong>clientes</strong> de Supabase.
    </div>
</div>

<style>
    :global(body) {
        background: #080d17;
        color: #e8eef7;
    }

    .page {
        width: 100%;
        max-width: 1450px;
        margin: auto;
    }

    .heading {
        display: flex;
        justify-content: space-between;
        align-items: center;
        gap: 20px;
        margin-bottom: 28px;
    }

    .eyebrow {
        color: #62aef7;
        font-size: 10px;
        font-weight: 700;
        letter-spacing: 1.6px;
    }

    h2 {
        margin: 8px 0;
        font-size: 27px;
    }

    .heading p, .panel-heading span {
        color: #8494aa;
        font-size: 13px;
        margin: 0;
    }

    button {
        cursor: pointer;
        font: inherit;
    }

    .refresh {
        background: #1677e8;
        border: 0;
        border-radius: 8px;
        padding: 11px 16px;
        color: white;
        font-size: 12px;
        font-weight: 600;
    }

    .refresh:hover {
        background: #2789fa;
    }

    .stats {
        display: grid;
        grid-template-columns: repeat(3, minmax(0, 1fr));
        gap: 16px;
        margin-bottom: 25px;
    }

    .stat-card {
        display: flex;
        align-items: center;
        gap: 15px;
        padding: 21px;
        background: #0d1726;
        border: 1px solid #1d2b40;
        border-radius: 12px;
    }

    .stat-icon {
        width: 43px;
        height: 43px;
        display: grid;
        place-items: center;
        border-radius: 10px;
        background: #172c47;
        color: #65b3ff;
        font-size: 22px;
    }

    .stat-icon.blue {
        background: #10372f;
        color: #4bd5a1;
    }

    .stat-icon.purple {
        background: #292344;
        color: #b5a0ff;
    }

    .stat-label, .stat-card strong {
        display: block;
    }

    .stat-label {
        color: #91a0b5;
        font-size: 11px;
    }

    .stat-card strong {
        margin-top: 5px;
        font-size: 24px;
    }

    .panel {
        overflow: hidden;
        background: #0d1726;
        border: 1px solid #1d2b40;
        border-radius: 12px;
    }

    .panel-heading {
        display: flex;
        justify-content: space-between;
        align-items: center;
        gap: 15px;
        padding: 22px;
        border-bottom: 1px solid #1d2b40;
    }

    .panel-heading h3 {
        margin: 0 0 6px;
        font-size: 15px;
    }

    .panel-heading span {
        font-size: 11px;
    }

    .counter {
        padding: 7px 10px;
        border-radius: 6px;
        background: #172c47;
        color: #79bdff !important;
        white-space: nowrap;
    }

    .filters {
        display: flex;
        gap: 12px;
        padding: 18px 22px;
    }

    .search {
        display: flex;
        align-items: center;
        gap: 10px;
        flex: 1;
        padding: 0 13px;
        background: #080f1b;
        border: 1px solid #26364c;
        border-radius: 8px;
        color: #8295ad;
    }

    .search input {
        width: 100%;
        padding: 12px 0;
        background: transparent;
        border: 0;
        outline: none;
        color: white;
        font-size: 12px;
    }

    select {
        padding: 0 12px;
        background: #080f1b;
        border: 1px solid #26364c;
        border-radius: 8px;
        color: #c5d0df;
        font-size: 12px;
    }

    .table-wrap {
        overflow-x: auto;
    }

    table {
        width: 100%;
        border-collapse: collapse;
        text-align: left;
        white-space: nowrap;
    }

    th {
        padding: 14px 22px;
        background: #101d2e;
        color: #74869e;
        font-size: 10px;
        letter-spacing: 1px;
        font-weight: 700;
    }

    td {
        padding: 16px 22px;
        border-bottom: 1px solid #1a293c;
        font-size: 12px;
    }

    tbody tr:last-child td {
        border-bottom: 0;
    }

    tbody tr:hover {
        background: #111f31;
    }

    .identity {
        display: flex;
        align-items: center;
        gap: 11px;
    }

    .avatar {
        width: 37px;
        height: 37px;
        display: grid;
        place-items: center;
        border-radius: 10px;
        background: #183657;
        color: #83c5ff;
        font-weight: 700;
        font-size: 15px;
    }

    .identity strong, .identity small,
    .contact span, .contact small {
        display: block;
    }

    .identity strong {
        font-size: 12px;
    }

    .identity small, .contact small {
        margin-top: 5px;
        color: #74869e;
        font-size: 10px;
    }

    .contact span {
        color: #c5d0df;
    }

    .role {
        display: inline-block;
        padding: 6px 9px;
        border-radius: 5px;
        background: #17372f;
        color: #5cdaa8;
        font-size: 10px;
    }

    .role.admin {
        background: #292344;
        color: #b5a0ff;
    }

    .date {
        color: #91a0b5;
    }

    .empty {
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: center;
        min-height: 220px;
        padding: 25px;
        text-align: center;
        color: #91a0b5;
    }

    .empty strong {
        margin-top: 10px;
        color: #dce6f3;
    }

    .empty p {
        font-size: 12px;
    }

    .empty-icon {
        font-size: 30px;
    }

    .error strong {
        color: #ff8585;
    }

    .loader {
        width: 25px;
        height: 25px;
        border: 3px solid #26364c;
        border-top-color: #2789fa;
        border-radius: 50%;
        animation: spin 0.8s linear infinite;
    }

    @keyframes spin {
        to { transform: rotate(360deg); }
    }

    .note {
        display: flex;
        align-items: center;
        gap: 8px;
        margin-top: 18px;
        color: #8494aa;
        font-size: 11px;
    }

    .note strong {
        color: #b9c8da;
    }

    @media (max-width: 750px) {
        .stats {
            grid-template-columns: 1fr;
        }

        .heading {
            align-items: flex-start;
            flex-direction: column;
        }

        .filters {
            flex-direction: column;
        }

        select {
            min-height: 40px;
        }

        .panel-heading {
            padding: 16px;
        }

        th, td {
            padding: 13px;
        }
    }
</style>
  