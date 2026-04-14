<template>
  <article class="media box">
    <div class="media-left score-box" v-if="show_score">
      <p>
        <span class="score">{{ score }}</span>
      </p>
    </div>
    <div class="media-content">
      <div class="content">
        <p>
          <a :href="link"><strong>{{ title }}</strong></a>
          <br>
          Submitted by <a :href="`https://news.ycombinator.com/user?id=${user}`">{{user}}</a> 2 hours ago | <a
          :href="comment_link">{{ comment_count }} comments</a>
        </p>
      </div>
    </div>
  </article>
</template>
<style lang="stylus">
  .score {
    font-weight bold
    background-color #fedf0e
    padding 5px
    border-radius 10px
  }

  .score-box {
    padding-top 10px
  }
</style>
<script>
import { Flags } from '../utils/flag'

export default {
  props: {
    title: {
      type: String,
      required: true,
      default: 'Untitled'
    },
    user: {
      type: String,
      required: true,
      default: 'anonymous'
    },
    link: {
      type: String,
      default: '#'
    },
    comment_link: {
      type: String,
      default: '#'
    },
    score: {
      type: Number,
      default: 0
    },
    comment_count: {
      type: Number,
      default: 0
    }
  },
  data () {
    return {
      show_score: Flags.score.isEnabled()
    }
  }
}
</script>
