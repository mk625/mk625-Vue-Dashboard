
<script setup>
    defineProps({
        title: {
            type: String,
        },
        count: {
            type: String,
        },
        description: {
            type: String
        }
    })
</script>


<template>
    <div class="base-card">
        
    </div>
</template>


<style scoped>
    .base-card {
        padding: 20px;
        border: 1px solid var(--c-border-default);
        border-radius: 6px;
        box-shadow: var(--box-shadow-default);
    }
</style>
