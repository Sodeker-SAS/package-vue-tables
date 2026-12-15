<script setup>
/**
 * Tabla de captura: filas y columnas que el usuario arma y llena. Sirve para
 * cualquier grilla editable (detalles de un documento, tablas de parámetros,
 * matrices de valores) porque no sabe qué hay en cada celda: la app pinta los
 * campos por slot.
 *
 * Es controlada: nunca modifica `columns` ni `rows`. Reordenar columnas emite
 * `update:columns` con el nuevo orden (sirve `v-model:columns`); agregar o quitar
 * filas y columnas solo avisa con un evento, y la app decide (confirmar, abrir un
 * modal, armar la fila nueva…). Cada acción se enciende o se apaga con props.
 *
 * Opcionales: filas hijas que se despliegan bajo su fila (`children-key`), selección
 * de filas con casillas (`selectable`) y atajos para duplicar o quitar la fila que
 * tiene el foco. Una columna con `ownCell` deja que su slot pinte el <td> completo,
 * para apps que ya tienen celdas editables propias.
 */
import { computed, nextTick, onBeforeUnmount, onMounted, ref, useSlots, watch } from 'vue';
import { paginationItems } from '../utils/pagination.js';
import { moveItem } from '../utils/reorder.js';
import { matchesShortcut, parseShortcut } from '../utils/shortcut.js';

const props = defineProps({
    /** id del <table>. */
    id: { type: String, default: null },
    /**
     * Columnas: { key, label, width?, minWidth?, align?: 'start'|'center'|'end', wrap?,
     * headerClass?, cellClass?, draggable?: false, editable?: false, removable?: false, ownCell? }.
     * `draggable`, `editable` y `removable` en false bloquean esa acción solo en esa columna.
     * `ownCell`: el slot de la celda pinta su propio <td> (la tabla no lo envuelve).
     */
    columns: { type: Array, required: true },
    rows: { type: Array, required: true },
    /** Campo que identifica cada fila, o función `(row, index) => llave`. Sin él, la posición. */
    rowKey: { type: [String, Function], default: null },
    /** Campo que identifica cada columna. */
    columnKey: { type: String, default: 'key' },
    /** Valor de la celda que se muestra si la app no usa slot: `(row, column) => valor`. */
    cellValue: { type: Function, default: (row, column) => row?.[column.key] },

    /* ---------- Acciones (todas se apagan con `readonly`) ---------- */
    canAddRows: { type: Boolean, default: true },
    canRemoveRows: { type: Boolean, default: true },
    canAddColumns: { type: Boolean, default: false },
    canEditColumns: { type: Boolean, default: false },
    canRemoveColumns: { type: Boolean, default: false },
    /** Arrastrar el encabezado (o Alt+← / Alt+→ con el foco en él) para mover la columna. */
    canReorderColumns: { type: Boolean, default: false },
    /** Solo lectura: oculta todas las acciones. */
    readonly: { type: Boolean, default: false },
    /** Topes: al llegar, el botón de agregar se oculta. */
    maxRows: { type: Number, default: null },
    maxColumns: { type: Number, default: null },

    /* ---------- Teclado y foco ---------- */
    /** Atajo para agregar fila: 'Alt+A', 'Ctrl+Enter'… Sin valor, no hay atajo. */
    addRowShortcut: { type: String, default: null },
    /** 'focus': el atajo solo actúa con el foco dentro de la tabla. 'global': en toda la página. */
    shortcutScope: { type: String, default: 'focus', validator: (value) => ['focus', 'global'].includes(value) },
    /** Al aparecer una fila nueva, pone el foco en su primer campo. */
    focusNewRow: { type: Boolean, default: true },

    /* ---------- Apariencia ---------- */
    /** Número de fila en la primera columna. */
    rowNumbers: { type: Boolean, default: true },
    /** Líneas entre columnas y borde alrededor. */
    bordered: { type: Boolean, default: true },
    striped: { type: Boolean, default: false },
    /** A ras de la tarjeta, como el DataTable (sin borde lateral). */
    flush: { type: Boolean, default: false },
    /** 'sm' para celdas compactas con campos pequeños. */
    size: { type: String, default: 'md', validator: (value) => ['sm', 'md'].includes(value) },
    /** Herramientas de la columna: 'hover' las muestra al pasar el puntero (siempre en pantallas táctiles). */
    columnTools: { type: String, default: 'hover', validator: (value) => ['hover', 'always'].includes(value) },
    /** La fila «Nueva fila» queda visible aunque la tabla se desplace a la derecha. */
    stickyAddRow: { type: Boolean, default: true },
    /** Quita las flechas de subir y bajar de los campos numéricos de las celdas. */
    hideNumberSpinners: { type: Boolean, default: true },
    /** Filas por página, con el mismo paginador del DataTable. 0: todas, sin paginador. */
    pageLength: { type: Number, default: 0 },
    /** Clase extra por fila: fija o `(row, index) => string|object|array`. */
    rowClass: { type: [Function, String, Array, Object], default: null },

    /* ---------- Filas hijas ---------- */
    /** Campo de cada fila con sus filas hijas. Sin él, la tabla no tiene filas hijas. */
    childrenKey: { type: String, default: null },
    /** `(row) => boolean`: la fila se puede desplegar aunque aún no tenga hijas. Sin ella, solo las que tienen. */
    rowExpandable: { type: Function, default: null },
    /** `false`: las filas hijas se muestran siempre, sin flecha para ocultarlas. */
    collapsible: { type: Boolean, default: true },
    /** `(row) => boolean`: muestra «Agregar fila hija» bajo las hijas de esa fila. */
    canAddChildRow: { type: Function, default: null },

    /* ---------- Selección ---------- */
    /** Casilla en cada fila y «todas» en el encabezado. Funciona también en `readonly`. */
    selectable: { type: Boolean, default: false },
    /** Llaves (texto) de las filas marcadas; sirve `v-model:selected-keys`. */
    selectedKeys: { type: Array, default: () => [] },
    /** `(row, { isChild, parent }) => boolean`: qué filas se pueden marcar. Sin ella, todas las principales. */
    rowSelectable: { type: Function, default: null },

    /* ---------- Atajos de fila ---------- */
    /** Atajo (o lista de atajos) para duplicar la fila con el foco: emite `duplicate-row`. */
    duplicateRowShortcut: { type: [String, Array], default: null },
    /** Atajo (o lista: `['Alt+Delete', 'Alt+Backspace']`) para quitar la fila con el foco: emite `remove-row`. */
    removeRowShortcut: { type: [String, Array], default: null },
    /**
     * Selector de un contenedor (la tarjeta, por ejemplo) que cuenta como «dentro de la
     * tabla» para los atajos con alcance `focus`.
     */
    shortcutContainer: { type: String, default: null },

    /* ---------- Rótulos ---------- */
    addRowLabel: { type: String, default: 'Nueva fila' },
    addColumnLabel: { type: String, default: 'Agregar columna' },
    editColumnLabel: { type: String, default: 'Editar columna' },
    removeColumnLabel: { type: String, default: 'Eliminar columna' },
    removeRowLabel: { type: String, default: 'Eliminar fila' },
    dragColumnLabel: { type: String, default: 'Arrastre para mover la columna' },
    emptyText: { type: String, default: 'Sin filas.' },
    noColumnsText: { type: String, default: 'Sin columnas.' },
    addChildRowLabel: { type: String, default: 'Agregar fila' },
    expandRowLabel: { type: String, default: 'Mostrar filas hijas' },
    collapseRowLabel: { type: String, default: 'Ocultar filas hijas' },
    selectRowLabel: { type: String, default: 'Seleccionar fila' },
    selectAllLabel: { type: String, default: 'Seleccionar todas' },
});

const emit = defineEmits([
    'update:columns',
    'column-moved',
    'add-column',
    'edit-column',
    'remove-column',
    'add-row',
    'remove-row',
    'duplicate-row',
    'add-child-row',
    'toggle-row',
    'update:selectedKeys',
    'selection-change',
]);

const slots = useSlots();
const root = ref(null);
const body = ref(null);

/* ---------- Llaves ---------- */

function columnId(column, index) {
    return column?.[props.columnKey] ?? index;
}

function rowId(row, index) {
    if (typeof props.rowKey === 'function') return props.rowKey(row, index);
    if (props.rowKey) return row?.[props.rowKey] ?? index;
    return index;
}

/* ---------- Qué se muestra ---------- */

const editable = computed(() => !props.readonly);
const rowsReached = computed(() => props.maxRows !== null && props.rows.length >= props.maxRows);
const columnsReached = computed(() => props.maxColumns !== null && props.columns.length >= props.maxColumns);

const showAddRow = computed(() => editable.value && props.canAddRows && props.columns.length > 0 && !rowsReached.value);
const showAddColumn = computed(() => editable.value && props.canAddColumns && !columnsReached.value);
const showRemoveRow = computed(() => editable.value && props.canRemoveRows);
/** Última columna: el + del encabezado y la papelera (o el slot `row-actions`) de cada fila. */
const hasActionsColumn = computed(() => showAddColumn.value || showRemoveRow.value || !!slots['row-actions']);
/** Columnas antes de las de datos: número, casilla y flecha. */
const leadingColumns = computed(() => (props.rowNumbers ? 1 : 0) + (props.selectable ? 1 : 0) + (hasToggleColumn.value ? 1 : 0));
const totalColumns = computed(() => props.columns.length + leadingColumns.value + (hasActionsColumn.value ? 1 : 0));

function canDrag(column) {
    return editable.value && props.canReorderColumns && column?.draggable !== false && props.columns.length > 1;
}

function canEdit(column) {
    return editable.value && props.canEditColumns && column?.editable !== false;
}

function canRemove(column) {
    return editable.value && props.canRemoveColumns && column?.removable !== false;
}

function alignClass(column) {
    return {
        'is-center': column?.align === 'center',
        'is-end': column?.align === 'end',
        'is-wrap': column?.wrap,
    };
}

function columnStyle(column) {
    const style = {};
    if (column?.width) style.width = column.width;
    if (column?.minWidth) style.minWidth = column.minWidth;
    return Object.keys(style).length ? style : null;
}

function rowClasses(row, index, context = { isChild: false, parent: null, childIndex: null }) {
    return typeof props.rowClass === 'function' ? props.rowClass(row, index, context) : props.rowClass;
}

/* ---------- Mover columnas ---------- */

const dragIndex = ref(null);
const overIndex = ref(null);

function moveColumn(from, to) {
    if (from === to || to < 0 || to >= props.columns.length) return;
    const column = props.columns[from];
    emit('update:columns', moveItem(props.columns, from, to));
    emit('column-moved', { column, from, to });
}

function onDragStart(event, index) {
    dragIndex.value = index;
    // Firefox no arrastra sin datos en el dataTransfer.
    event.dataTransfer?.setData('text/plain', String(index));
    if (event.dataTransfer) event.dataTransfer.effectAllowed = 'move';
}

function onDragOver(index) {
    if (dragIndex.value !== null) overIndex.value = index;
}

function onDrop(index) {
    if (dragIndex.value !== null) moveColumn(dragIndex.value, index);
    endDrag();
}

function endDrag() {
    dragIndex.value = null;
    overIndex.value = null;
}

/** Alternativa sin mouse: Alt+← y Alt+→ con el foco en el encabezado. */
async function onHeaderKeydown(event, index) {
    if (!event.altKey || !['ArrowLeft', 'ArrowRight'].includes(event.key)) return;
    if (!canDrag(props.columns[index])) return;
    event.preventDefault();
    const to = index + (event.key === 'ArrowLeft' ? -1 : 1);
    if (to < 0 || to >= props.columns.length) return;
    moveColumn(index, to);
    await nextTick();
    root.value?.querySelectorAll('thead .vt-editable__column')[to]?.focus();
}

/* ---------- Paginación ---------- */

// Cliente, como el DataTable: se pinta solo la página actual, pero el número de
// fila y el índice de los eventos y slots siguen siendo los de `rows`.
const page = ref(1);
const paginated = computed(() => props.pageLength > 0);
const perPage = computed(() => (paginated.value ? props.pageLength : Math.max(props.rows.length, 1)));
const lastPage = computed(() => Math.max(1, Math.ceil(props.rows.length / perPage.value)));
const firstIndex = computed(() => (page.value - 1) * perPage.value);
const pageRows = computed(() => props.rows.slice(firstIndex.value, firstIndex.value + perPage.value));
const pages = computed(() => paginationItems(page.value, lastPage.value));

const rangeText = computed(() => {
    const total = props.rows.length;
    const noun = total === 1 ? 'fila' : 'filas';
    const last = Math.min(firstIndex.value + perPage.value, total);
    return `${firstIndex.value + 1}–${last} de ${total.toLocaleString('es-CO')} ${noun}`;
});

function goToPage(target) {
    if (target >= 1 && target <= lastPage.value) page.value = target;
}

function pageOf(index) {
    return Math.floor(index / perPage.value) + 1;
}

// Al quitar filas la página puede dejar de existir: queda en la última.
watch(lastPage, (last) => {
    if (page.value > last) page.value = last;
});

/* ---------- Filas hijas ---------- */

const collapsed = ref(new Set());

function childrenOf(row) {
    if (!props.childrenKey) return [];
    const children = row?.[props.childrenKey];
    return Array.isArray(children) ? children : [];
}

function isExpandable(row) {
    if (!props.childrenKey) return false;
    if (typeof props.rowExpandable === 'function' && props.rowExpandable(row)) return true;
    return childrenOf(row).length > 0;
}

/** Las filas hijas se ven de entrada; el usuario las oculta con la flecha. */
function isExpanded(row, index) {
    return !props.collapsible || !collapsed.value.has(String(rowId(row, index)));
}

function toggleRow(row, index) {
    const key = String(rowId(row, index));
    const next = new Set(collapsed.value);
    const expanded = next.has(key);
    if (expanded) next.delete(key);
    else next.add(key);
    collapsed.value = next;
    emit('toggle-row', row, index, expanded);
}

const hasToggleColumn = computed(() => !!props.childrenKey && props.rows.some((row) => isExpandable(row)));

function showAddChild(row) {
    return editable.value && typeof props.canAddChildRow === 'function' && !!props.canAddChildRow(row);
}

/**
 * Lo que pinta el <tbody> de la página: cada fila, sus hijas si está desplegada y la
 * fila «Agregar fila hija». `rowIndex` es siempre el de la fila principal en `rows`.
 */
const pageEntries = computed(() => {
    const entries = [];
    pageRows.value.forEach((row, offset) => {
        const rowIndex = firstIndex.value + offset;
        const key = rowId(row, rowIndex);
        const expandable = isExpandable(row);
        const expanded = expandable && isExpanded(row, rowIndex);
        entries.push({ type: 'row', key, row, rowIndex, isChild: false, parent: null, childIndex: null, expandable, expanded });
        if (!expanded) return;
        childrenOf(row).forEach((child, childIndex) => {
            entries.push({
                type: 'row',
                key: `${key}::${rowId(child, childIndex)}`,
                row: child,
                rowIndex,
                isChild: true,
                parent: row,
                childIndex,
                expandable: false,
                expanded: false,
            });
        });
        if (showAddChild(row)) entries.push({ type: 'add-child', key: `${key}::add`, row, rowIndex });
    });
    return entries;
});

function slotScope(entry, column, columnIndex) {
    return {
        row: entry.row,
        column,
        rowIndex: entry.rowIndex,
        columnIndex,
        value: props.cellValue(entry.row, column),
        isChild: entry.isChild,
        parent: entry.parent,
        childIndex: entry.childIndex,
        expandable: entry.expandable,
        expanded: entry.expanded,
        toggle: () => toggleRow(entry.row, entry.rowIndex),
    };
}

function rowContext(entry) {
    return { isChild: entry.isChild, parent: entry.parent, childIndex: entry.childIndex };
}

function entryClasses(entry) {
    return [
        entry.isChild ? rowClasses(entry.row, entry.rowIndex, rowContext(entry)) : rowClasses(entry.row, entry.rowIndex),
        { 'is-child': entry.isChild, 'is-selected': isSelected(entry) },
    ];
}

/* ---------- Selección ---------- */

/**
 * Llave de la fila en `selected-keys`: la de `row-key`, también para las hijas (deben
 * ser únicas en toda la tabla). Sin `row-key`, la posición, con la del padre delante.
 */
function selectionKey(row, index, parent = null) {
    const own = String(rowId(row, index));
    if (!parent || props.rowKey) return own;
    return `${rowId(parent, props.rows.indexOf(parent))}::${own}`;
}

function canSelect(row, context) {
    if (!props.selectable) return false;
    if (typeof props.rowSelectable === 'function') return !!props.rowSelectable(row, context);
    return !context.isChild;
}

/** Todas las filas que se pueden marcar, en todas las páginas (las hijas, si están a la vista). */
const selectableEntries = computed(() => {
    if (!props.selectable) return [];
    const entries = [];
    props.rows.forEach((row, rowIndex) => {
        if (canSelect(row, { isChild: false, parent: null })) {
            entries.push({ key: selectionKey(row, rowIndex), row });
        }
        if (!isExpandable(row) || !isExpanded(row, rowIndex)) return;
        childrenOf(row).forEach((child, childIndex) => {
            if (canSelect(child, { isChild: true, parent: row })) {
                entries.push({ key: selectionKey(child, childIndex, row), row: child });
            }
        });
    });
    return entries;
});

const selectedSet = computed(() => new Set((props.selectedKeys || []).map(String)));
const allSelected = computed(
    () => selectableEntries.value.length > 0 && selectableEntries.value.every((entry) => selectedSet.value.has(entry.key)),
);
const someSelected = computed(() => !allSelected.value && selectableEntries.value.some((entry) => selectedSet.value.has(entry.key)));

function entrySelectionKey(entry) {
    return entry.isChild ? selectionKey(entry.row, entry.childIndex, entry.parent) : selectionKey(entry.row, entry.rowIndex);
}

function entrySelectable(entry) {
    return canSelect(entry.row, { isChild: entry.isChild, parent: entry.parent });
}

function isSelected(entry) {
    return props.selectable && selectedSet.value.has(entrySelectionKey(entry));
}

function emitSelection(keys) {
    const unique = [...new Set(keys.map(String))];
    emit('update:selectedKeys', unique);
    emit('selection-change', {
        keys: unique,
        rows: selectableEntries.value.filter((entry) => unique.includes(entry.key)).map((entry) => entry.row),
    });
}

function toggleSelection(entry, checked) {
    const key = entrySelectionKey(entry);
    const next = new Set(selectedSet.value);
    if (checked) next.add(key);
    else next.delete(key);
    emitSelection([...next]);
}

function toggleAll(checked) {
    emitSelection(checked ? selectableEntries.value.map((entry) => entry.key) : []);
}

// Una fila que desaparece (o deja de poderse marcar) sale de la selección.
watch(selectableEntries, (entries) => {
    if (!props.selectable || !selectedSet.value.size) return;
    const valid = new Set(entries.map((entry) => entry.key));
    const kept = [...selectedSet.value].filter((key) => valid.has(key));
    if (kept.length !== selectedSet.value.size) emitSelection(kept);
});

/* ---------- Filas ---------- */

function requestAddRow() {
    if (showAddRow.value) emit('add-row');
}

const FOCUSABLE = 'input:not([disabled]):not([type="hidden"]), select:not([disabled]), textarea:not([disabled]), [contenteditable="true"]';

// Al aparecer filas nuevas se muestra la página de la primera de ellas y el
// foco va a su primer campo.
watch(
    () => props.rows.map((row, index) => rowId(row, index)),
    async (keys, previous) => {
        if (!previous || keys.length <= previous.length) return;
        const before = new Set(previous);
        const index = keys.findIndex((key) => !before.has(key));
        if (index < 0) return;
        page.value = pageOf(index);
        if (!props.focusNewRow) return;
        await nextTick();
        const tr = body.value?.querySelector(`:scope > tr[data-vt-key="${CSS.escape(String(keys[index]))}"]`);
        tr?.querySelector(FOCUSABLE)?.focus();
    },
);

/* ---------- Atajos ---------- */

const shortcut = computed(() => parseShortcut(props.addRowShortcut));
const parseShortcuts = (value) => (Array.isArray(value) ? value : [value]).map(parseShortcut).filter(Boolean);
const duplicateShortcuts = computed(() => parseShortcuts(props.duplicateRowShortcut));
const removeShortcuts = computed(() => parseShortcuts(props.removeRowShortcut));

/** Última fila que tuvo el foco: la de los atajos de duplicar y quitar. */
const focusedKey = ref(null);

function onFocusIn(event) {
    const tr = event.target?.closest?.('tr[data-vt-key]');
    if (tr && body.value?.contains(tr)) focusedKey.value = tr.getAttribute('data-vt-key');
}

function shortcutContainerElement() {
    if (!props.shortcutContainer) return null;
    return root.value?.closest(props.shortcutContainer) ?? document.querySelector(props.shortcutContainer);
}

function focusInScope() {
    const active = document.activeElement;
    if (root.value?.contains(active)) return true;
    return !!shortcutContainerElement()?.contains(active);
}

function focusedEntry() {
    if (focusedKey.value === null) return null;
    return pageEntries.value.find((entry) => entry.type === 'row' && String(entry.key) === focusedKey.value) ?? null;
}

/** Saca el foco del campo para que la app reciba su último valor antes de duplicar o quitar. */
async function flushActiveField() {
    const active = document.activeElement;
    if (root.value?.contains(active) && active?.matches?.('input, textarea, [contenteditable="true"]')) {
        active.blur();
        await nextTick();
    }
}

async function onKeydown(event) {
    if (shortcut.value && matchesShortcut(event, shortcut.value)) {
        if (!showAddRow.value) return;
        if (props.shortcutScope === 'focus' && !focusInScope()) return;
        event.preventDefault();
        event.stopPropagation();
        requestAddRow();
        return;
    }
    const duplicate = duplicateShortcuts.value.some((parsed) => matchesShortcut(event, parsed));
    const remove = !duplicate && removeShortcuts.value.some((parsed) => matchesShortcut(event, parsed));
    if (!editable.value || (!duplicate && !remove) || !focusInScope()) return;
    const entry = focusedEntry();
    if (!entry) return;
    event.preventDefault();
    event.stopPropagation();
    await flushActiveField();
    emit(duplicate ? 'duplicate-row' : 'remove-row', entry.row, entry.rowIndex, rowContext(entry));
}

// En captura: el atajo gana a los campos de la celda (Alt+Retroceso dentro de un input).
onMounted(() => window.addEventListener('keydown', onKeydown, true));
onBeforeUnmount(() => window.removeEventListener('keydown', onKeydown, true));
</script>

<template>
    <div
        ref="root"
        class="vt-editable"
        @focusin="onFocusIn"
        :class="{
            'is-bordered': bordered,
            'is-striped': striped,
            'is-flush': flush,
            'is-sm': size === 'sm',
            'is-tools-always': columnTools === 'always',
            'is-no-spinners': hideNumberSpinners,
        }"
    >
        <div class="vt-editable__frame">
            <table :id="id" class="vt-editable__table">
                <thead>
                    <tr>
                        <th v-if="rowNumbers" scope="col" class="vt-editable__index">#</th>
                        <th v-if="selectable" scope="col" class="vt-editable__select">
                            <input
                                type="checkbox"
                                class="vt-editable__check"
                                :checked="allSelected"
                                :indeterminate.prop="someSelected"
                                :disabled="!selectableEntries.length"
                                :title="selectAllLabel"
                                :aria-label="selectAllLabel"
                                @change="toggleAll($event.target.checked)"
                            />
                        </th>
                        <th v-if="hasToggleColumn" scope="col" class="vt-editable__toggle" aria-hidden="true"></th>
                        <th
                            v-for="(column, index) in columns"
                            :key="columnId(column, index)"
                            scope="col"
                            class="vt-editable__column"
                            :class="[
                                alignClass(column),
                                column.headerClass,
                                {
                                    'is-draggable': canDrag(column),
                                    'is-dragging': dragIndex === index,
                                    'is-drop-target': overIndex === index && dragIndex !== index,
                                },
                            ]"
                            :style="columnStyle(column)"
                            :draggable="canDrag(column) ? 'true' : undefined"
                            :tabindex="canDrag(column) ? 0 : undefined"
                            :title="canDrag(column) ? dragColumnLabel : undefined"
                            @dragstart="canDrag(column) && onDragStart($event, index)"
                            @dragover.prevent="onDragOver(index)"
                            @dragleave="overIndex = null"
                            @drop.prevent="onDrop(index)"
                            @dragend="endDrag"
                            @keydown="onHeaderKeydown($event, index)"
                        >
                            <div class="vt-editable__head">
                                <i v-if="canDrag(column)" class="ri-draggable vt-editable__grip" aria-hidden="true"></i>
                                <slot :name="`head-${columnId(column, index)}`" :column="column" :index="index">
                                    <slot name="head" :column="column" :index="index">
                                        <button
                                            v-if="canEdit(column)"
                                            type="button"
                                            class="vt-editable__label is-button"
                                            :title="editColumnLabel"
                                            @click="emit('edit-column', column, index)"
                                        >
                                            {{ column.label }}
                                        </button>
                                        <span v-else class="vt-editable__label">{{ column.label }}</span>
                                    </slot>
                                </slot>
                                <div v-if="canEdit(column) || canRemove(column) || $slots['column-tools']" class="vt-editable__tools">
                                    <slot name="column-tools" :column="column" :index="index" />
                                    <button
                                        v-if="canEdit(column)"
                                        type="button"
                                        class="vt-editable__icon"
                                        :title="editColumnLabel"
                                        :aria-label="`${editColumnLabel} ${column.label ?? ''}`"
                                        @click="emit('edit-column', column, index)"
                                    >
                                        <i class="ri-pencil-line" aria-hidden="true"></i>
                                    </button>
                                    <button
                                        v-if="canRemove(column)"
                                        type="button"
                                        class="vt-editable__icon is-danger"
                                        :title="removeColumnLabel"
                                        :aria-label="`${removeColumnLabel} ${column.label ?? ''}`"
                                        @click="emit('remove-column', column, index)"
                                    >
                                        <i class="ri-delete-bin-line" aria-hidden="true"></i>
                                    </button>
                                </div>
                            </div>
                        </th>
                        <th v-if="hasActionsColumn" scope="col" class="vt-editable__actions">
                            <button
                                v-if="showAddColumn"
                                type="button"
                                class="vt-editable__add-column"
                                :title="addColumnLabel"
                                :aria-label="addColumnLabel"
                                @click="emit('add-column')"
                            >
                                <i class="ri-add-line" aria-hidden="true"></i>
                            </button>
                        </th>
                    </tr>
                </thead>

                <tbody ref="body">
                    <tr v-if="!columns.length" class="vt-editable__empty-row">
                        <td :colspan="totalColumns">
                            <slot name="no-columns">
                                <div class="vt-editable__empty">{{ noColumnsText }}</div>
                            </slot>
                        </td>
                    </tr>
                    <tr v-else-if="!rows.length" class="vt-editable__empty-row">
                        <td :colspan="totalColumns">
                            <slot name="empty">
                                <div class="vt-editable__empty">{{ emptyText }}</div>
                            </slot>
                        </td>
                    </tr>
                    <template v-else>
                        <template v-for="entry in pageEntries" :key="entry.key">
                            <tr
                                v-if="entry.type === 'row'"
                                class="vt-editable__row"
                                :class="entryClasses(entry)"
                                :data-vt-key="entry.key"
                            >
                                <td v-if="rowNumbers" class="vt-editable__index">{{ entry.isChild ? '' : entry.rowIndex + 1 }}</td>
                                <td v-if="selectable" class="vt-editable__select">
                                    <input
                                        v-if="entrySelectable(entry)"
                                        type="checkbox"
                                        class="vt-editable__check"
                                        :checked="isSelected(entry)"
                                        :title="selectRowLabel"
                                        :aria-label="selectRowLabel"
                                        @change="toggleSelection(entry, $event.target.checked)"
                                    />
                                </td>
                                <td v-if="hasToggleColumn" class="vt-editable__toggle">
                                    <button
                                        v-if="entry.expandable && collapsible"
                                        type="button"
                                        class="vt-editable__icon"
                                        :title="entry.expanded ? collapseRowLabel : expandRowLabel"
                                        :aria-label="entry.expanded ? collapseRowLabel : expandRowLabel"
                                        :aria-expanded="entry.expanded ? 'true' : 'false'"
                                        @click="toggleRow(entry.row, entry.rowIndex)"
                                    >
                                        <i :class="entry.expanded ? 'ri-arrow-down-s-line' : 'ri-arrow-right-s-line'" aria-hidden="true"></i>
                                    </button>
                                </td>
                                <template v-for="(column, columnIndex) in columns" :key="columnId(column, columnIndex)">
                                    <!-- La celda propia de la app trae su <td>. -->
                                    <slot
                                        v-if="column.ownCell"
                                        :name="`cell-${columnId(column, columnIndex)}`"
                                        v-bind="slotScope(entry, column, columnIndex)"
                                    >
                                        <slot name="cell" v-bind="slotScope(entry, column, columnIndex)" />
                                    </slot>
                                    <td v-else :class="[alignClass(column), column.cellClass]">
                                        <slot :name="`cell-${columnId(column, columnIndex)}`" v-bind="slotScope(entry, column, columnIndex)">
                                            <slot name="cell" v-bind="slotScope(entry, column, columnIndex)">
                                                {{ cellValue(entry.row, column) }}
                                            </slot>
                                        </slot>
                                    </td>
                                </template>
                                <td v-if="hasActionsColumn" class="vt-editable__actions">
                                    <slot
                                        name="row-actions"
                                        :row="entry.row"
                                        :rowIndex="entry.rowIndex"
                                        :isChild="entry.isChild"
                                        :parent="entry.parent"
                                        :childIndex="entry.childIndex"
                                    >
                                        <button
                                            v-if="showRemoveRow"
                                            type="button"
                                            class="vt-editable__icon is-danger is-soft"
                                            :title="removeRowLabel"
                                            :aria-label="`${removeRowLabel} ${entry.rowIndex + 1}`"
                                            @click="emit('remove-row', entry.row, entry.rowIndex, rowContext(entry))"
                                        >
                                            <i class="ri-delete-bin-5-line" aria-hidden="true"></i>
                                        </button>
                                    </slot>
                                </td>
                            </tr>
                            <tr v-else class="vt-editable__add-child-row">
                                <td v-if="leadingColumns" :colspan="leadingColumns"></td>
                                <td :colspan="columns.length + (hasActionsColumn ? 1 : 0)">
                                    <slot name="add-child-row" :row="entry.row" :rowIndex="entry.rowIndex" :add="() => emit('add-child-row', entry.row, entry.rowIndex)">
                                        <button
                                            type="button"
                                            class="vt-editable__add-row-button"
                                            @click="emit('add-child-row', entry.row, entry.rowIndex)"
                                        >
                                            <i class="ri-corner-down-right-line vt-editable__connector" aria-hidden="true"></i>
                                            <i class="ri-add-line" aria-hidden="true"></i>
                                            {{ addChildRowLabel }}
                                        </button>
                                    </slot>
                                </td>
                            </tr>
                        </template>
                    </template>
                </tbody>

                <tfoot v-if="showAddRow || $slots.footer">
                    <tr v-if="showAddRow" class="vt-editable__add-row">
                        <td :colspan="totalColumns">
                            <div class="vt-editable__add-row-content" :class="{ 'is-sticky': stickyAddRow }">
                                <slot name="add-row" :add="requestAddRow">
                                    <button type="button" class="vt-editable__add-row-button" @click="requestAddRow">
                                        <i class="ri-add-line" aria-hidden="true"></i>
                                        {{ addRowLabel }}
                                    </button>
                                    <span v-if="addRowShortcut" class="vt-editable__shortcut">{{ addRowShortcut }}</span>
                                </slot>
                            </div>
                        </td>
                    </tr>
                    <slot name="footer" :columns="columns" :totalColumns="totalColumns" />
                </tfoot>
            </table>
        </div>

        <div v-if="paginated && rows.length" class="vt-editable__footer">
            <div class="vt-editable__range" role="status" aria-live="polite">{{ rangeText }}</div>

            <nav v-if="lastPage > 1" class="vt-editable__pagination" aria-label="Páginas">
                <button
                    type="button"
                    class="vt-editable__page"
                    aria-label="Anterior"
                    :disabled="page <= 1"
                    @click="goToPage(page - 1)"
                >
                    <i class="ri-arrow-left-s-line" aria-hidden="true"></i>
                </button>
                <template v-for="entry in pages" :key="`${entry.type}-${entry.value}`">
                    <span v-if="entry.type === 'ellipsis'" class="vt-editable__page is-ellipsis" aria-hidden="true">…</span>
                    <button
                        v-else
                        type="button"
                        class="vt-editable__page"
                        :class="{ 'is-active': entry.value === page }"
                        :aria-current="entry.value === page ? 'page' : undefined"
                        @click="goToPage(entry.value)"
                    >
                        {{ entry.value }}
                    </button>
                </template>
                <button
                    type="button"
                    class="vt-editable__page"
                    aria-label="Siguiente"
                    :disabled="page >= lastPage"
                    @click="goToPage(page + 1)"
                >
                    <i class="ri-arrow-right-s-line" aria-hidden="true"></i>
                </button>
            </nav>
        </div>
    </div>
</template>

<style scoped>
/*
 * Ningún color fijo: todo sale de las variables del tema de cada proyecto
 * (--vz-* de Velzon), con los valores de fábrica de respaldo. Son las mismas
 * variables --vt-* del DataTable, así las dos tablas se ven del mismo sistema.
 */
.vt-editable {
    --vt-border: var(--vz-border-color, #e9ebec);
    --vt-radius: var(--vz-border-radius, 0.25rem);
    --vt-surface: var(--vz-secondary-bg, #fff);
    --vt-head-bg: rgba(var(--vz-body-color-rgb, 33, 37, 41), 0.012);
    --vt-foot-bg: var(--vz-light, #f3f6f9);
    --vt-muted: var(--vz-secondary-color, #878a99);
    --vt-text: var(--vz-body-color, #212529);
    --vt-primary: var(--vz-primary, #25a0e2);
    --vt-primary-rgb: var(--vz-primary-rgb, 37, 160, 226);
    --vt-primary-ink: var(--vz-primary-text-emphasis, #1f88c0);
    --vt-danger: var(--vz-danger, #f06548);
    --vt-danger-rgb: var(--vz-danger-rgb, 240, 101, 72);
    --vt-zebra: rgba(var(--vz-body-color-rgb, 33, 37, 41), 0.025);
    --vt-child-bg: var(--vz-light-bg-subtle, rgba(var(--vz-body-color-rgb, 33, 37, 41), 0.02));
    --vt-cell-x: 0.75rem;
    --vt-cell-y: 0.6rem;
    --vt-card-x: var(--vz-card-spacer-x, 1rem);
    --vt-line: var(--vz-border-width, 1px) solid var(--vt-border);

    color: var(--vt-text);
    font-size: var(--vz-body-font-size, 0.8125rem);
}

.vt-editable.is-sm {
    --vt-cell-x: 0.5rem;
    --vt-cell-y: 0.4rem;
}

/* ---------- Contenedor ---------- */

.vt-editable__frame {
    overflow-x: auto;
    background-color: var(--vt-surface);
}

.vt-editable.is-bordered .vt-editable__frame {
    border: var(--vt-line);
    border-radius: 0;
}

/* A ras de la tarjeta, como el DataTable: sale del relleno del card-body. */
.vt-editable.is-flush .vt-editable__frame {
    margin-inline: calc(-1 * var(--vt-card-x));
    border-inline: 0;
    border-radius: 0;
}

.vt-editable__table {
    width: 100%;
    margin: 0;
    border-collapse: separate;
    border-spacing: 0;
}

.vt-editable__table th,
.vt-editable__table td {
    padding: var(--vt-cell-y) var(--vt-cell-x);
    text-align: start;
    vertical-align: middle;
    white-space: nowrap;
    border-bottom: var(--vt-line);
}

.vt-editable__table tbody tr:last-child td {
    border-bottom: 0;
}

.vt-editable.is-bordered .vt-editable__table th + th,
.vt-editable.is-bordered .vt-editable__table td + td {
    border-left: var(--vt-line);
}

.vt-editable__table .is-center {
    text-align: center;
}

.vt-editable__table .is-end {
    text-align: end;
}

.vt-editable__table .is-wrap {
    white-space: normal;
}

.vt-editable.is-striped .vt-editable__row:nth-child(even) td {
    background-color: var(--vt-zebra);
}

/* ---------- Encabezado ---------- */

.vt-editable__table thead th {
    background-color: var(--vt-head-bg);
    font-weight: 600;
}

.vt-editable__column.is-draggable {
    cursor: grab;
}

.vt-editable__column.is-dragging {
    opacity: 0.45;
}

.vt-editable__column.is-drop-target {
    box-shadow: inset 3px 0 0 var(--vt-primary);
    background-color: rgba(var(--vt-primary-rgb), 0.08);
}

.vt-editable__column:focus-visible {
    outline: 2px solid rgba(var(--vt-primary-rgb), 0.45);
    outline-offset: -2px;
}

.vt-editable__head {
    display: flex;
    align-items: center;
    gap: 0.35rem;
}

.vt-editable__table th.is-center .vt-editable__head {
    justify-content: center;
}

.vt-editable__table th.is-end .vt-editable__head {
    justify-content: flex-end;
}

.vt-editable__grip {
    color: var(--vt-muted);
}

.vt-editable__label {
    color: var(--vt-muted);
    font-weight: 600;
}

.vt-editable__label.is-button {
    padding: 0;
    border: 0;
    background: none;
    font: inherit;
    cursor: pointer;
}

.vt-editable__label.is-button:hover {
    color: var(--vt-primary-ink);
}

.vt-editable__tools {
    display: inline-flex;
    gap: 0.1rem;
    margin-left: auto;
    opacity: 0;
    transition: opacity 0.15s;
}

.vt-editable__column:hover .vt-editable__tools,
.vt-editable__column:focus-within .vt-editable__tools,
.vt-editable.is-tools-always .vt-editable__tools {
    opacity: 1;
}

@media (hover: none) {
    .vt-editable__tools {
        opacity: 1;
    }
}

/* ---------- Botones de ícono ---------- */

.vt-editable__icon,
.vt-editable__add-column {
    display: inline-grid;
    place-items: center;
    width: 1.6rem;
    height: 1.6rem;
    padding: 0;
    border: 0;
    border-radius: var(--vt-radius);
    background: none;
    color: var(--vt-muted);
    cursor: pointer;
}

.vt-editable__icon:hover {
    background-color: rgba(var(--vt-primary-rgb), 0.1);
    color: var(--vt-primary-ink);
}

.vt-editable__icon.is-danger:hover {
    background-color: rgba(var(--vt-danger-rgb), 0.12);
    color: var(--vt-danger);
}

.vt-editable__icon.is-soft.is-danger {
    background-color: rgba(var(--vt-danger-rgb), 0.12);
    color: var(--vt-danger);
}

.vt-editable__icon.is-soft.is-danger:hover {
    background-color: var(--vt-danger);
    color: var(--vt-surface);
}

.vt-editable__add-column {
    background-color: rgba(var(--vt-primary-rgb), 0.12);
    color: var(--vt-primary-ink);
}

.vt-editable__add-column:hover {
    background-color: var(--vt-primary);
    color: var(--vt-surface);
}

.vt-editable__icon:focus-visible,
.vt-editable__add-column:focus-visible,
.vt-editable__label.is-button:focus-visible,
.vt-editable__add-row-button:focus-visible {
    outline: 2px solid rgba(var(--vt-primary-rgb), 0.45);
    outline-offset: 2px;
}

/* ---------- Columnas fijas ---------- */

.vt-editable__table .vt-editable__index {
    width: 1%;
    color: var(--vt-muted);
    text-align: center;
    font-variant-numeric: tabular-nums;
}

.vt-editable__table .vt-editable__actions {
    width: 1%;
    text-align: center;
}

/* ---------- Selección y filas hijas ---------- */

.vt-editable__table .vt-editable__select,
.vt-editable__table .vt-editable__toggle {
    width: 1%;
    text-align: center;
}

.vt-editable__table .vt-editable__toggle {
    padding-inline: 0.25rem;
}

.vt-editable__check {
    width: 1rem;
    height: 1rem;
    margin: 0;
    accent-color: var(--vt-primary);
    cursor: pointer;
    vertical-align: middle;
}

.vt-editable__check:disabled {
    cursor: default;
}

.vt-editable__row.is-selected > td {
    background-color: rgba(var(--vt-primary-rgb), 0.06);
}

/* Fila hija: tono suave y una marca del primario a la izquierda de la primera columna de datos. */
.vt-editable__row.is-child > td,
.vt-editable__row.is-child > :deep(td) {
    background-color: var(--vt-child-bg);
}

.vt-editable__add-child-row td {
    background-color: var(--vt-child-bg);
    padding-block: 0.4rem;
}

.vt-editable__connector {
    color: var(--vt-muted);
    margin-right: 0.15rem;
}

/* Celdas propias de la app (`ownCell`): las mismas líneas que las demás. */
.vt-editable__row > :deep(td) {
    vertical-align: middle;
    border-bottom: var(--vt-line);
}

.vt-editable.is-bordered .vt-editable__row > :deep(td + td) {
    border-left: var(--vt-line);
}

.vt-editable__table tbody > .vt-editable__row:last-child > :deep(td) {
    border-bottom: 0;
}

/* ---------- Vacíos ---------- */

.vt-editable__empty {
    padding: 1.25rem 0.5rem;
    color: var(--vt-muted);
    text-align: center;
    white-space: normal;
}

/* ---------- Pie: nueva fila ---------- */

.vt-editable__add-row td {
    border-top: var(--vt-line);
    border-bottom: 0;
    background-color: var(--vt-foot-bg);
}

/* Fija al borde izquierdo visible aunque la tabla se desplace a la derecha. */
.vt-editable__add-row-content {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
}

.vt-editable__add-row-content.is-sticky {
    position: sticky;
    left: var(--vt-cell-x);
}

.vt-editable__add-row-button {
    display: inline-flex;
    align-items: center;
    gap: 0.25rem;
    padding: 0;
    border: 0;
    background: none;
    color: var(--vt-primary);
    font: inherit;
    font-weight: 600;
    cursor: pointer;
}

.vt-editable__add-row-button:hover {
    color: var(--vt-primary-ink);
    text-decoration: underline;
}

.vt-editable__shortcut {
    color: var(--vt-muted);
    font-size: 0.75rem;
}

/* ---------- Campos numéricos sin flechas (los pinta la app por slot) ---------- */

.vt-editable.is-no-spinners :deep(input[type='number']::-webkit-outer-spin-button),
.vt-editable.is-no-spinners :deep(input[type='number']::-webkit-inner-spin-button) {
    -webkit-appearance: none;
    margin: 0;
}

.vt-editable.is-no-spinners :deep(input[type='number']) {
    -moz-appearance: textfield;
    appearance: textfield;
}

@media (prefers-reduced-motion: reduce) {
    .vt-editable__tools {
        transition: none;
    }
}

/* ---------- Pie: rango y páginas (los mismos del DataTable) ---------- */

.vt-editable__footer {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    gap: 0.75rem;
    padding-top: 0.75rem;
    color: var(--vt-muted);
}

.vt-editable__range {
    font-variant-numeric: tabular-nums;
}

.vt-editable__pagination {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 0.25rem;
}

.vt-editable__page {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    min-width: 2rem;
    height: 2rem;
    padding: 0 0.5rem;
    border: 0;
    border-radius: var(--vt-radius);
    background-color: transparent;
    color: var(--vt-text);
    font: inherit;
    font-variant-numeric: tabular-nums;
    cursor: pointer;
    transition: background-color 0.15s ease, color 0.15s ease;
}

.vt-editable__page i {
    font-size: 1.1rem;
    line-height: 1;
}

.vt-editable__page:hover:not(:disabled):not(.is-active):not(.is-ellipsis) {
    background-color: var(--vz-tertiary-bg, #f3f6f9);
}

.vt-editable__page:focus-visible {
    outline: 2px solid rgba(var(--vt-primary-rgb), 0.45);
    outline-offset: 1px;
}

/* La página actual, en tono suave del primario. */
.vt-editable__page.is-active {
    background-color: rgba(var(--vt-primary-rgb), 0.12);
    color: var(--vt-primary-ink);
    font-weight: 600;
    cursor: default;
}

.vt-editable__page:disabled {
    opacity: 0.4;
    cursor: default;
}

.vt-editable__page.is-ellipsis {
    min-width: 1.5rem;
    padding: 0;
    color: var(--vt-muted);
    cursor: default;
}
</style>
