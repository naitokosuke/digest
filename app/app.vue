<script setup lang="ts">
const { data: feeds, status } = await useFetch('/api/feeds')
</script>

<template>
  <div>
    <NuxtRouteAnnouncer />
    <header>
      <h1>Digest</h1>
    </header>
    <main>
      <p v-if="status === 'pending'">Loading...</p>
      <p v-else-if="status === 'error'">Failed to load feeds</p>
      <section v-else>
        <FeedCard
          v-for="feed in feeds"
          :key="feed.url"
          :title="feed.title"
          :description="feed.description"
          :url="feed.url"
          :image="feed.image"
          :published-at="feed.publishedAt"
          :source="feed.source"
        />
      </section>
    </main>
  </div>
</template>

<!-- eslint-disable-next-line vue/require-scoped-style -->
<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

:root {
  color-scheme: light dark;
}

body {
  font-family: system-ui, -apple-system, sans-serif;
  background: light-dark(#f5f5f5, #121212);
  color: light-dark(#333, #e6e2da);
  line-height: 1.6;
}
</style>

<style scoped>
div {
  max-width: 1200px;
  margin: 0 auto;
  padding: 24px;

  header {
    margin-bottom: 32px;

    h1 {
      font-family: 'Playfair Display', serif;
      font-size: 2rem;
      font-weight: 700;
    }
  }

  main {
    p {
      text-align: center;
      padding: 48px;
      color: light-dark(#666, #b0aaa0);
    }

    section {
      display: grid;
      grid-template-columns: minmax(0, 90%);
      justify-content: center;
      gap: 24px;
    }
  }
}
</style>
