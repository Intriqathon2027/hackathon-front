<script setup lang="ts">
  import { useI18n } from 'vue-i18n'
  import { configurationService } from '@/services/configurationService'
  import { Section } from '@/types/legal_texts'
  import { ref, onMounted, computed } from 'vue'
import { ConfigurationKey } from '@/utils/configuration/configurationKey'

  const { t, locale } = useI18n()

  const terms_and_conditions = ref<Section[] | null>(null)

  const currentLocale = computed<'en' | 'fr'>(() => locale.value as 'en' | 'fr')

  onMounted(async () => {
    try {
      const response = await configurationService.findOne(ConfigurationKey.LEGAL)
      terms_and_conditions.value = response.value.terms
    } catch (error) {
      console.error('Error fetching terms and conditions:', error)
    }
  })
</script>

<template>
  <v-container class="py-12 max-w-3xl mx-auto">
    <h1 class="text-3xl font-bold mb-6">
      {{ t('legal.termsConditions') }}
    </h1>

    <div v-for="section in terms_and_conditions ?? []" :key="section.id" class="mb-6">
      <h2 class="text-xl font-semibold mt-6 mb-2">
        {{ section.title[currentLocale] }}
      </h2>
      <p>
        {{ section.content[currentLocale] }}
      </p>
    </div>
  </v-container>
</template>
