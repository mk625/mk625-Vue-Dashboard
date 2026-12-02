<script setup>
    // imports
        import { computed, ref, useId } from 'vue';
    // \\\ imports

    // props
    const props = defineProps({
        input_id: {
            type: String,
            default: ''
        },
        // native accept string. e.g. ".pdf,.png" or "image/*"
        accept: {
            type: String,
            default: ''
        },
        multiple: {
            type: Boolean,
            default: false
        },
        // 0 = no size limit
        max_size_mb: {
            type: Number,
            default: 0
        },
        // 0 = no count limit (only used when multiple)
        max_files: {
            type: Number,
            default: 0
        },
        title: {
            type: String,
            default: 'Click to upload'
        },
        hint: {
            type: String,
            default: 'or drag and drop your file here'
        },
        disabled: {
            type: Boolean,
            default: false
        },
        aria_invalid: {
            type: Boolean,
            default: false
        },
        full_width: {
            type: Boolean,
            default: false
        }
    });
    // \\\ props

    // model (always an array of File objects)
    const files = defineModel({
        type: Array,
        default: () => []
    });
    // \\\ model

    // events
    const emit = defineEmits(['change', 'remove', 'error']);
    // \\\ events

    // state
    const generatedId = useId();
    const inputRef = ref(null);
    const isDragging = ref(false);
    const errors = ref([]);
    // \\\ state

    // computed
    const fieldId = computed(() => props.input_id || `file-input-${generatedId}`);
    const errorId = computed(() => `${fieldId.value}-errors`);

    const acceptRules = computed(() => {
        return props.accept
            .split(',')
            .map((rule) => rule.trim().toLowerCase())
            .filter(Boolean);
    });

    const hasErrors = computed(() => errors.value.length > 0);

    const limitText = computed(() => {
        const parts = [];

        if (props.accept) {
            parts.push(props.accept.replaceAll(',', ', '));
        }

        if (props.max_size_mb) {
            parts.push(`Max ${props.max_size_mb} MB`);
        }

        if (props.multiple && props.max_files) {
            parts.push(`Up to ${props.max_files} files`);
        }

        return parts.join(' • ');
    });
    // \\\ computed

    // helpers
    function formatSize(bytes) {
        if (bytes < 1024) {
            return `${bytes} B`;
        }

        if (bytes < 1024 * 1024) {
            return `${(bytes / 1024).toFixed(1)} KB`;
        }

        return `${(bytes / (1024 * 1024)).toFixed(1)} MB`;
    }

    function isAccepted(file) {
        if (!acceptRules.value.length) {
            return true;
        }

        const fileName = file.name.toLowerCase();
        const fileType = file.type.toLowerCase();

        return acceptRules.value.some((rule) => {
            if (rule.startsWith('.')) {
                return fileName.endsWith(rule);
            }

            if (rule.endsWith('/*')) {
                return fileType.startsWith(rule.slice(0, -1));
            }

            return fileType === rule;
        });
    }

    function isSameFile(a, b) {
        return a.name === b.name
            && a.size === b.size
            && a.lastModified === b.lastModified;
    }
    // \\\ helpers

    // methods
    function addFiles(incoming) {
        if (props.disabled || !incoming.length) {
            return;
        }

        const nextErrors = [];
        const validFiles = [];

        incoming.forEach((file) => {
            if (!isAccepted(file)) {
                nextErrors.push(`${file.name}: file type is not supported`);
                return;
            }

            if (props.max_size_mb && file.size > props.max_size_mb * 1024 * 1024) {
                nextErrors.push(`${file.name}: file is larger than ${props.max_size_mb} MB`);
                return;
            }

            validFiles.push(file);
        });

        let nextFiles;

        if (props.multiple) {
            nextFiles = [...files.value];

            validFiles.forEach((file) => {
                if (nextFiles.some((existing) => isSameFile(existing, file))) {
                    return;
                }

                if (props.max_files && nextFiles.length >= props.max_files) {
                    nextErrors.push(`${file.name}: maximum ${props.max_files} files allowed`);
                    return;
                }

                nextFiles.push(file);
            });
        } else {
            if (validFiles.length > 1) {
                nextErrors.push('Only one file can be uploaded');
            }

            nextFiles = validFiles.length ? [validFiles[0]] : [...files.value];
        }

        errors.value = nextErrors;

        if (nextErrors.length) {
            emit('error', nextErrors);
        }

        if (nextFiles.length !== files.value.length || nextFiles.some((file, i) => file !== files.value[i])) {
            files.value = nextFiles;
            emit('change', nextFiles);
        }
    }

    function handleInputChange(event) {
        addFiles(Array.from(event.target.files || []));

        // allow selecting the same file again after removing it
        event.target.value = '';
    }

    function handleDrop(event) {
        isDragging.value = false;
        addFiles(Array.from(event.dataTransfer?.files || []));
    }

    function handleDragOver() {
        if (!props.disabled) {
            isDragging.value = true;
        }
    }

    function handleDragLeave() {
        isDragging.value = false;
    }

    function removeFile(index) {
        const removed = files.value[index];
        const nextFiles = files.value.filter((_, i) => i !== index);

        files.value = nextFiles;
        errors.value = [];
        emit('remove', removed);
        emit('change', nextFiles);
    }

    function clear() {
        files.value = [];
        errors.value = [];
        emit('change', []);
    }

    function open() {
        inputRef.value?.click();
    }

    function focus() {
        inputRef.value?.focus();
    }

    defineExpose({
        open,
        focus,
        clear
    });
    // \\\ methods
</script>


<template>
    <div :class="['file-input', { 'file-input--full': full_width }]">
        <!-- Drop zone -->
        <label
            :for="fieldId"
            :class="[
                'file-input__zone',
                {
                    'file-input__zone--dragging': isDragging,
                    'file-input__zone--disabled': disabled,
                    'file-input__zone--invalid': aria_invalid || hasErrors
                }
            ]"
            @dragenter.prevent="handleDragOver"
            @dragover.prevent="handleDragOver"
            @dragleave.prevent="handleDragLeave"
            @drop.prevent="handleDrop"
        >
            <input
                :id="fieldId"
                ref="inputRef"
                class="file-input__native"
                type="file"
                :accept="accept || undefined"
                :multiple="multiple"
                :disabled="disabled"
                :aria-invalid="aria_invalid || hasErrors ? 'true' : undefined"
                :aria-describedby="hasErrors ? errorId : undefined"
                @change="handleInputChange"
            />

            <i class="bi bi-cloud-arrow-up file-input__icon" aria-hidden="true"></i>

            <span class="file-input__text">
                <strong class="file-input__title">{{ title }}</strong>
                <span class="file-input__hint">{{ hint }}</span>
            </span>

            <small v-if="limitText" class="file-input__limits">{{ limitText }}</small>
        </label>

        <!-- Errors -->
        <ul
            v-if="hasErrors"
            :id="errorId"
            class="file-input__errors"
            role="alert"
        >
            <li
                v-for="message in errors"
                :key="message"
                class="file-input__error"
            >
                {{ message }}
            </li>
        </ul>

        <!-- Selected files -->
        <ul v-if="files.length" class="file-input__list">
            <li
                v-for="(file, index) in files"
                :key="`${file.name}-${file.size}-${file.lastModified}`"
                class="file-input__item"
            >
                <i class="bi bi-file-earmark file-input__item-icon" aria-hidden="true"></i>

                <span class="file-input__item-info">
                    <span class="file-input__item-name">{{ file.name }}</span>
                    <small class="file-input__item-size">{{ formatSize(file.size) }}</small>
                </span>

                <button
                    class="file-input__remove"
                    type="button"
                    :aria-label="`Remove ${file.name}`"
                    :disabled="disabled"
                    @click="removeFile(index)"
                >
                    <i class="bi bi-x-lg" aria-hidden="true"></i>
                </button>
            </li>
        </ul>
    </div>
</template>


<style scoped lang="scss">
    .file-input {
        max-width: 420px;
        width: 100%;
    }

    .file-input--full {
        max-width: none;
    }

    /* drop zone */
        .file-input__zone {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            gap: 4px;
            width: 100%;
            padding: 24px 16px;
            background-color: var(--c-gray-99);
            text-align: center;
            border: 1px dashed var(--c-input-br);
            border-radius: var(--br-radius-input);
            cursor: pointer;
            transition: var(--default-trans);
            position: relative;
        }

        .file-input__zone:hover,
        .file-input__zone--dragging {
            background-color: var(--c-app-theme__shade-90);
            border-color: var(--c-app-theme);
        }

        .file-input__zone:focus-within {
            border-color: var(--c-input-br-foc);
            box-shadow: var(--input-box-shad-foc);
        }

        .file-input__zone--invalid {
            border-color: var(--c-status__red);
        }

        .file-input__zone--disabled {
            opacity: 0.6;
            cursor: not-allowed;
        }

        .file-input__zone--disabled:hover {
            background-color: var(--c-gray-99);
            border-color: var(--c-input-br);
        }

        .file-input__native {
            @include visually-hidden;
        }

        .file-input__icon {
            font-size: 28px;
            color: var(--c-app-theme);
        }

        .file-input__text {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: center;
            gap: 4px;
        }

        .file-input__title {
            font-weight: var(--fw-medium);
            color: var(--c-app-theme);
        }

        .file-input__hint {
            color: var(--c-text-secondary);
        }

        .file-input__limits {
            font-size: 12px;
            color: var(--c-text-secondary);
        }
    /* \\\ drop zone */

    /* errors */
        .file-input__errors {
            margin-top: 6px;
            list-style: none;
        }

        .file-input__error {
            font-size: 12px;
            color: var(--c-status__red);
        }
    /* \\\ errors */

    /* selected files */
        .file-input__list {
            display: flex;
            flex-direction: column;
            gap: 8px;
            margin-top: 10px;
            list-style: none;
        }

        .file-input__item {
            display: flex;
            align-items: center;
            gap: 10px;
            padding: 8px 10px;
            background-color: var(--c-white);
            border: 1px solid var(--c-border-default);
            border-radius: var(--br-radius-input);
        }

        .file-input__item-icon {
            font-size: 20px;
            color: var(--c-text-secondary);
        }

        .file-input__item-info {
            display: flex;
            flex: 1;
            flex-direction: column;
            min-width: 0;
        }

        .file-input__item-name {
            overflow: hidden;
            text-overflow: ellipsis;
            white-space: nowrap;
        }

        .file-input__item-size {
            font-size: 12px;
            color: var(--c-text-secondary);
        }

        .file-input__remove {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            width: 28px;
            height: 28px;
            background-color: transparent;
            color: var(--c-text-secondary);
            border: none;
            border-radius: 50%;
            cursor: pointer;
            transition: var(--fast-trans);
        }

        .file-input__remove:hover {
            background-color: var(--c-gray-95);
            color: var(--c-status__red);
        }

        .file-input__remove:focus-visible {
            outline: 2px solid var(--c-input-br-foc);
        }

        .file-input__remove:disabled {
            opacity: 0.6;
            cursor: not-allowed;
        }
    /* \\\ selected files */
</style>
