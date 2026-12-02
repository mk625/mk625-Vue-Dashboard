<script setup>
    // imports
        import { ref } from 'vue';
        import MFileInput from '@/components/ui/input/MFileInput.vue';
        import MInputLabel from '@/components/ui/input/MInputLabel.vue';
    // \\\ imports

    // state
        const profilePhoto = ref([]);
        const documents = ref([]);
    // \\\ state
</script>


<template>
    <div class="settings-home">
        <h1>Settings Home</h1>

        <!-- File input demo -->
        <section class="settings-home__section">
            <h2 class="settings-home__title">File Upload Demo</h2>

            <div class="settings-home__field">
                <MInputLabel label_name="Profile Photo (single, images only)" html_for="profile-photo" />
                <MFileInput
                    v-model="profilePhoto"
                    input_id="profile-photo"
                    accept="image/*"
                    :max_size_mb="2"
                />
            </div>

            <div class="settings-home__field">
                <MInputLabel label_name="Documents (multiple)" html_for="documents" />
                <MFileInput
                    v-model="documents"
                    input_id="documents"
                    accept=".pdf,.doc,.docx,.png,.jpg"
                    multiple
                    :max_size_mb="5"
                    :max_files="3"
                />
            </div>
        </section>
        <!-- \\\ File input demo -->
    </div>
</template>


<style scoped>
    .settings-home {
        padding: 20px;
    }

    .settings-home__section {
        display: flex;
        flex-direction: column;
        gap: 20px;
        margin-top: 20px;
    }

    .settings-home__field {
        display: flex;
        flex-direction: column;
        gap: 5px;
    }
</style>
