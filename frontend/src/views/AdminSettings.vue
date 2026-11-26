<script setup lang="ts">
import { Save } from 'lucide-vue-next'
import { useSiteSettings } from '../composables/useSiteSettings'
import AdminMail from '../components/AdminMail.vue'
import AdminDataTransfer from '../components/AdminDataTransfer.vue'
import ImageField from '../components/media/ImageField.vue'
import NavigationSettings from '../components/NavigationSettings.vue'

const { form, dirty, busy, error, save, refreshForm } = useSiteSettings()
</script>
<template>
  <div class="admin-page settings-page">
    <header class="admin-page-heading">
      <h1>Settings</h1>
    </header>
    <p
      v-if="error"
      class="form-error"
      role="alert"
    >
      {{ error }}
    </p>
    <form @submit.prevent="save">
      <fieldset
        class="settings-form-fields"
        :disabled="busy"
      >
        <section class="content-panel settings-section">
          <h2>Site information</h2>
          <div class="settings-fields">
            <label>
              Site title
              <input
                v-model="form.title"
                required
                maxlength="100"
              />
            </label>
            <label>
              Posts per page
              <input
                v-model.number="form.posts_per_page"
                type="number"
                min="1"
                max="30"
                required
              />
            </label>
            <label class="wide">
              Site description
              <textarea
                v-model="form.description"
                rows="2"
                maxlength="500"
              />
            </label>
            <ImageField
              v-model="form.cover"
              label="Home cover"
              :disabled="busy"
            />
            <ImageField
              v-model="form.logo"
              label="Logo"
              :disabled="busy"
            />
            <label>
              Default author
              <input
                v-model="form.author"
                required
                maxlength="100"
              />
            </label>
            <ImageField
              v-model="form.author_image"
              label="Author image"
              :disabled="busy"
            />
            <label class="wide">
              Author bio
              <textarea
                v-model="form.author_bio"
                rows="2"
                maxlength="500"
              />
            </label>
          </div>
        </section>
        <NavigationSettings v-model="form.navigation" />
        <button
          class="button-primary"
          :disabled="busy"
        >
          <Save :size="16" />
          {{ busy ? 'Saving…' : 'Save settings' }}
        </button>
        <span
          v-if="dirty"
          class="settings-unsaved muted"
          role="status"
        >
          Unsaved changes
        </span>
      </fieldset>
    </form>
    <AdminMail />
    <AdminDataTransfer @imported="refreshForm" />
  </div>
</template>
<style scoped>
.settings-form-fields {
  border: 0;
  padding: 0;
  margin: 0;
  min-width: 0;
}
.settings-unsaved {
  display: inline-block;
  margin-left: 16px;
  font-size: 12px;
}
</style>
