<script setup lang="ts">
import type { Client } from '@gradio/client'
import { ref } from 'vue'

const input = ref('')
const imageUrl = ref<string | null>(null)
const generatedFor = ref<string | null>(null)
const loading = ref(false)
const error = ref<string | null>(null)

async function generate() {
  const name = input.value.trim()
  if (!name || loading.value) return

  imageUrl.value = null
  generatedFor.value = null
  error.value = null
  loading.value = true

  let app: Client | undefined
  try {
    const { Client } = await import('@gradio/client')
    app = await Client.connect('mrfakename/Z-Image-Turbo', { record_history: false })
    const { data } = await app.predict<[string | { url?: string }, number]>('/generate_image', {
      prompt: `video game cover art for "${name}", digital painting, detailed, vibrant`,
      width: 1024,
      height: 576,
    })
    const image = data?.[0]
    const url = typeof image === 'string' ? image : image?.url
    if (!url) throw new Error('Z-Image-Turbo returned no image')

    imageUrl.value = url
    generatedFor.value = name
  } catch (e) {
    error.value = e instanceof Error && /ZeroGPU (quota|runs limit)/i.test(e.message)
      ? 'Лимит бесплатной генерации Hugging Face исчерпан. Попробуйте позже.'
      : 'Не удалось создать обложку. Попробуйте позже.'
  } finally {
    app?.close()
    loading.value = false
  }
}
</script>

<template>
  <div>
    <div class="widget">
      <form class="search-row" @submit.prevent="generate">
        <input
          v-model="input"
          class="game-input themed-input"
          type="text"
          placeholder="Название игры"
          :disabled="loading"
        />
        <button class="btn-primary" type="submit" :disabled="loading || !input.trim()">
          {{ loading ? '...' : 'Создать' }}
        </button>
      </form>

      <div v-if="loading" class="hint-text">Генерация может занять несколько секунд...</div>
      <div v-if="error" class="error-text" role="alert">{{ error }}</div>
    </div>

    <div v-if="imageUrl" class="image-wrap">
      <img :src="imageUrl" :alt="generatedFor ?? ''" class="cover-image" />
    </div>
  </div>
</template>

<style scoped>
.search-row {
  display: flex;
  gap: 0.75rem;
  margin-bottom: 1.25rem;
}

.game-input {
  flex: 1;
  min-width: 0;
}

.hint-text {
  font-size: 0.85rem;
  opacity: 0.65;
}

.error-text {
  color: var(--color-accent);
  font-size: 0.9rem;
}

.image-wrap {
  width: 100%;
  border-radius: 8px;
  overflow: hidden;
  border: 1px solid var(--color-primary);
  margin-top: 1.25rem;
}

.cover-image {
  display: block;
  width: 100%;
  height: auto;
}
</style>
