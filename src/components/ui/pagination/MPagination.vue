
<script setup>
    import { computed } from 'vue'

    // Props
    const props = defineProps({
        modelValue: {
            type: Number,
            default: 1,
        },
        total: {
            type: Number,
            default: 0,
        },
        pageSize: {
            type: Number,
            default: 10,
        },
        pageSizes: {
            type: Array,
            default: () => [10, 20, 50, 100],
        },
        size: {
            type: String,
            default: 'default',
            validator: value => ['small', 'default', 'large'].includes(value),
        },
        siblingCount: {
            type: Number,
            default: 1,
        },
        showTotal: {
            type: Boolean,
            default: true,
        },
        showSizeChanger: {
            type: Boolean,
            default: false,
        },
        disabled: {
            type: Boolean,
            default: false,
        },
        align: {
            type: String,
            default: 'end',
            validator: value => ['start', 'center', 'end'].includes(value),
        },
    })

    // Emits
    const emit = defineEmits([
        'update:modelValue',
        'update:pageSize',
        'change',
        'current-change',
        'size-change',
    ])

    // Computed properties
    const pageCount = computed(() => {
        const total = Math.max(0, props.total)
        const pageSize = Math.max(1, props.pageSize)

        return Math.max(1, Math.ceil(total / pageSize))
    })

    const currentPage = computed(() => {
        return Math.min(Math.max(1, props.modelValue), pageCount.value)
    })

    const startRecord = computed(() => {
        if (props.total <= 0) {
            return 0
        }

        return (currentPage.value - 1) * props.pageSize + 1
    })

    const endRecord = computed(() => {
        return Math.min(
            currentPage.value * props.pageSize,
            Math.max(0, props.total),
        )
    })

    const visiblePages = computed(() => {
        const total = pageCount.value
        const current = currentPage.value
        const sibling = Math.max(0, Math.floor(props.siblingCount))

        if (total <= 7 + sibling * 2) {
            return Array.from(
                { length: total },
                (_, index) => index + 1,
            )
        }

        const left = Math.max(2, current - sibling)
        const right = Math.min(total - 1, current + sibling)

        const showLeftDots = left > 2
        const showRightDots = right < total - 1

        if (!showLeftDots && showRightDots) {
            return [
                ...Array.from(
                    { length: 5 + sibling * 2 },
                    (_, index) => index + 1,
                ),
                'end-ellipsis',
                total,
            ]
        }

        if (showLeftDots && !showRightDots) {
            return [
                1,
                'start-ellipsis',
                ...Array.from(
                    { length: 5 + sibling * 2 },
                    (_, index) => total - (5 + sibling * 2) + index + 1,
                ),
            ]
        }

        return [
            1,
            'start-ellipsis',
            ...Array.from(
                { length: right - left + 1 },
                (_, index) => left + index,
            ),
            'end-ellipsis',
            total,
        ]
    })

    // Methods
    const changePage = page => {
        if (
            props.disabled ||
            page < 1 ||
            page > pageCount.value ||
            page === currentPage.value
        ) {
            return
        }

        emit('update:modelValue', page)
        emit('change', page, props.pageSize)
        emit('current-change', page)
    }

    const changePageSize = event => {
        const newSize = Number(event.target.value)

        if (
            props.disabled ||
            !props.pageSizes.includes(newSize) ||
            newSize === props.pageSize
        ) {
            return
        }

        emit('update:pageSize', newSize)
        emit('size-change', newSize)

        if (currentPage.value !== 1) {
            emit('update:modelValue', 1)
            emit('current-change', 1)
        }

        emit('change', 1, newSize)
    }
</script>

<template>
    <nav
        class="m-pagination"
        :class="[
            `m-pagination--${size}`,
            `m-pagination--${align}`,
            { 'm-pagination--disabled': disabled },
        ]"
        aria-label="Pagination"
    >
        <!-- Total records -->
        <span v-if="showTotal" class="m-pagination__total">
            {{ startRecord }}–{{ endRecord }} of {{ total }}
        </span>

        <!-- Page size selector -->
        <label v-if="showSizeChanger" class="m-pagination__size">
            <span class="m-pagination__sr-only">
                Rows per page
            </span>

            <select
                class="m-pagination__select"
                :value="pageSize"
                :disabled="disabled"
                @change="changePageSize"
            >
                <option
                    v-for="option in pageSizes"
                    :key="option"
                    :value="option"
                >
                    {{ option }} / page
                </option>
            </select>
        </label>

        <!-- Page navigation -->
        <ol class="m-pagination__list">
            <!-- First page -->
            <li class="m-pagination__item">
                <button
                    type="button"
                    class="m-pagination__btn m-pagination__nav"
                    aria-label="First page"
                    :disabled="disabled || currentPage === 1"
                    @click="changePage(1)"
                >
                    <span aria-hidden="true">«</span>
                </button>
            </li>

            <!-- Previous page -->
            <li class="m-pagination__item">
                <button
                    type="button"
                    class="m-pagination__btn m-pagination__nav"
                    aria-label="Previous page"
                    :disabled="disabled || currentPage === 1"
                    @click="changePage(currentPage - 1)"
                >
                    <span aria-hidden="true">‹</span>
                </button>
            </li>

            <!-- Page numbers -->
            <li
                v-for="(page, index) in visiblePages"
                :key="`${page}-${index}`"
                class="m-pagination__item"
            >
                <span
                    v-if="typeof page === 'string'"
                    class="m-pagination__ellipsis"
                    aria-hidden="true"
                >
                    …
                </span>

                <button
                    v-else
                    type="button"
                    class="m-pagination__btn"
                    :class="{
                        'm-pagination__btn--active': currentPage === page,
                    }"
                    :aria-label="`Page ${page}`"
                    :aria-current="currentPage === page ? 'page' : undefined"
                    :disabled="disabled"
                    @click="changePage(page)"
                >
                    {{ page }}
                </button>
            </li>

            <!-- Next page -->
            <li class="m-pagination__item">
                <button
                    type="button"
                    class="m-pagination__btn m-pagination__nav"
                    aria-label="Next page"
                    :disabled="disabled || currentPage === pageCount"
                    @click="changePage(currentPage + 1)"
                >
                    <span aria-hidden="true">›</span>
                </button>
            </li>

            <!-- Last page -->
            <li class="m-pagination__item">
                <button
                    type="button"
                    class="m-pagination__btn m-pagination__nav"
                    aria-label="Last page"
                    :disabled="disabled || currentPage === pageCount"
                    @click="changePage(pageCount)"
                >
                    <span aria-hidden="true">»</span>
                </button>
            </li>
        </ol>
    </nav>
</template>

<style scoped lang="scss">
    /* Pagination container */
    .m-pagination {
        display: flex;
        align-items: center;
        flex-wrap: wrap;
        gap: 12px;
        width: 100%;
        color: var(--c-text-primary);
        font-size: 13px;
    }

    .m-pagination--start {
        justify-content: flex-start;
    }

    .m-pagination--center {
        justify-content: center;
    }

    .m-pagination--end {
        justify-content: flex-end;
    }

    /* Total records */
    .m-pagination__total {
        color: var(--c-text-secondary);
        white-space: nowrap;
    }

    /* Page navigation list */
    .m-pagination__list {
        display: flex;
        align-items: center;
        gap: 4px;
        padding: 0;
        list-style: none;
    }

    .m-pagination__item {
        display: inline-flex;
        align-items: center;
        justify-content: center;
    }

    /* Page buttons */
    .m-pagination__btn {
        display: inline-flex;
        align-items: center;
        justify-content: center;
        min-width: 32px;
        height: 32px;
        padding: 0 8px;
        background-color: transparent;
        color: var(--c-text-primary);
        font: inherit;
        border: 1px solid var(--c-border-default);
        border-radius: 4px;
        cursor: pointer;
        transition: var(--fast-trans);
    }

    .m-pagination__btn:hover:not(:disabled) {
        color: var(--c-app-theme);
        border-color: var(--c-app-theme);
    }

    .m-pagination__btn--active {
        background-color: var(--c-app-theme);
        color: var(--c-white);
        border-color: var(--c-app-theme);
    }

    .m-pagination__btn--active:hover:not(:disabled) {
        background-color: var(--c-app-theme-hover);
        color: var(--c-white);
        border-color: var(--c-app-theme-hover);
    }

    .m-pagination__btn:focus-visible,
    .m-pagination__select:focus-visible {
        outline: 2px solid var(--c-app-theme);
        outline-offset: 2px;
    }

    .m-pagination__btn:disabled {
        opacity: 0.45;
        cursor: not-allowed;
    }

    .m-pagination__nav {
        font-size: 18px;
    }

    /* Ellipsis */
    .m-pagination__ellipsis {
        display: inline-flex;
        align-items: center;
        justify-content: center;
        min-width: 20px;
        color: var(--c-text-secondary);
    }

    /* Page size selector */
    .m-pagination__size {
        display: inline-flex;
        align-items: center;
    }

    .m-pagination__select {
        height: 32px;
        padding: 0 8px;
        background-color: var(--c-white);
        color: var(--c-text-primary);
        font: inherit;
        border: 1px solid var(--c-border-default);
        border-radius: 4px;
        cursor: pointer;
    }

    /* Screen reader only */
    .m-pagination__sr-only {
        position: absolute;
        width: 1px;
        height: 1px;
        padding: 0;
        overflow: hidden;
        clip: rect(0, 0, 0, 0);
        white-space: nowrap;
    }

    /* Small size */
    .m-pagination--small .m-pagination__btn {
        min-width: 26px;
        height: 26px;
        font-size: 12px;
    }

    .m-pagination--small .m-pagination__select {
        height: 26px;
        font-size: 12px;
    }

    /* Large size */
    .m-pagination--large .m-pagination__btn {
        min-width: 40px;
        height: 40px;
        font-size: 14px;
    }

    .m-pagination--large .m-pagination__select {
        height: 40px;
        font-size: 14px;
    }

    /* Disabled state */
    .m-pagination--disabled {
        opacity: 0.6;
    }

    /* Responsive */
    @media (max-width: 480px) {
        .m-pagination {
            justify-content: center;
            gap: 8px;
        }

        .m-pagination__total {
            width: 100%;
            text-align: center;
        }

        .m-pagination__list {
            gap: 2px;
        }

        .m-pagination__btn {
            min-width: 28px;
            padding: 0 5px;
        }
    }
</style>

