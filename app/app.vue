<script setup lang="ts">
const { data: navigation } = await useAsyncData('docs-navigation', () => queryCollectionNavigation('docs'))

provide('navigation', navigation)

const { t, locale, locales } = useI18n()
useLocaleHtmlAttrs()

// Link previews (Open Graph and X): defaults for every page, which pages
// refine with their own title, description and type. URLs are absolute,
// as previews need them.
const route = useRoute()
const siteUrl = useRuntimeConfig().public.siteUrl.replace(/\/$/, '')
const pageUrl = computed(() => siteUrl + (route.path === '/' ? '/' : route.path.replace(/\/$/, '')))
const ogImage = `${siteUrl}/og-image.png`
const ogLocale = computed(() => {
  const language = locales.value.find(l => l.code === locale.value)?.language ?? locale.value
  return language === 'en' ? 'en_US' : language.replace('-', '_')
})

useSeoMeta({
  titleTemplate: title => (title && title !== t('site.name') ? t('site.titleTemplate', { title }) : t('site.defaultTitle')),
  ogSiteName: () => t('site.name'),
  ogType: 'website',
  ogUrl: () => pageUrl.value,
  ogLocale: () => ogLocale.value,
  ogImage,
  ogImageType: 'image/png',
  ogImageWidth: 1200,
  ogImageHeight: 630,
  ogImageAlt: () => t('site.ogImageAlt'),
  twitterCard: 'summary_large_image',
  twitterImage: ogImage,
  twitterImageAlt: () => t('site.ogImageAlt'),
})

// The news feed, for feed readers that look for it on any page.
useHead(() => ({
  link: [
    { rel: 'alternate', type: 'application/atom+xml', href: '/feed.xml', title: t('news.feedTitle') },
    { rel: 'canonical', href: pageUrl.value },
  ],
}))
</script>

<template>
  <a class="skip-link" href="#main">{{ t('site.skipToContent') }}</a>
  <AppHeader />
  <main id="main" tabindex="-1">
    <NuxtLayout>
      <NuxtPage />
    </NuxtLayout>
  </main>
  <AppFooter />
  <ClientOnly>
    <AppSearch />
  </ClientOnly>
</template>
