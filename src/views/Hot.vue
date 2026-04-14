<template>
  <section>
    <div class="container">
      <div class="box" id="content">
        <h1 class="title">Hot posts</h1>
        <hr class="hr">
        <div v-if="loading" class="has-text-centered">
          <p>Loading stories...</p>
        </div>
        <div v-else-if="error" class="notification is-danger">
          <p>{{ error }}</p>
          <button class="button is-small" @click="fetchPosts">Retry</button>
        </div>
        <template v-else>
          <ListItem v-for="post in posts"
                    :key="post.id"
                    :title="post.title"
                    :link="post.url"
                    :score="post.score"
                    :user="post.by"
                    :comment_link="`https://news.ycombinator.com/item?id=${post.id}`"
                    :comment_count="post.descendants"
          />
        </template>
      </div>
    </div>
  </section>
</template>
<script>
import axios from 'axios'
import ListItem from '../components/ListItem'

const API_BASE = 'https://hacker-news.firebaseio.com/v0'

export default {
  components: { ListItem },
  data () {
    return {
      posts: [],
      loading: false,
      error: null
    }
  },
  async created () {
    await this.fetchPosts()
  },
  methods: {
    async fetchPosts () {
      this.loading = true
      this.error = null
      try {
        let response = await axios.get(`${API_BASE}/topstories.json`)
        const storyIds = response.data.slice(0, 20)
        const promises = storyIds.map(id => axios.get(`${API_BASE}/item/${id}.json`))
        const results = await Promise.all(promises)
        this.posts = results.map(r => r.data).filter(Boolean)
      } catch (err) {
        this.error = 'Failed to load stories. Please try again.'
        console.error('Failed to fetch top stories:', err)
      } finally {
        this.loading = false
      }
    }
  }
}
</script>
<style lang="stylus">
  #content {
    margin-left: 10px
    margin-right: 10px
  }
</style>
